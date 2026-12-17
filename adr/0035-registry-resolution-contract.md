# ADR-0035: Registry resolution contract (public-first, auth-fallback, classified failures)

**Status:** Accepted
**Date:** 2026-06-08

## Context

Bespok3d is moving the full plugin catalog online (alpha.24 goal). The catalog is a list-of-lists
graph (ADR-0012): the official root `main-index` references co-repo sub-lists, each of which lives in
its own repo. Plugin developers are first-class: a developer must be free to host their list/atom in a
repo they keep **private** or **public**, as they choose, and that hosting choice must never dictate
how the plugin is distributed or browsed. Friction here is friction for every future contributor.

Two defects made the old behaviour wrong for that world:

1. **Sub-lists were registered as `https://raw.githubusercontent.com/<owner>/<repo>/main/index.json`.**
   `raw.githubusercontent.com` serves public repos anonymously but returns 404 for private repos
   unless you pass an ephemeral, per-user `?token=` it mints in the browser (unstorable). So every
   private sub-list was invisible to the app, and the published index baked in a public-only assumption.
2. **The `github:` ref path always went through the authenticated connector** (`activeConnector().getFile`,
   which throws "Not connected to GitHub" with no token). So a brand-new user with no git connection
   could not browse even **public** lists. The official root forced a sign-in to see anything.

These are the same bug from opposite ends: the reference conflated *what to fetch* with *how to
authenticate*, and resolution was all-or-nothing on the user having a connection.

## Decision

A registry reference names a resource; it never encodes how to authenticate. Resolution is
**public-first with an authenticated fallback**, and failures are **classified** so the UI gives an
actionable message instead of a raw error.

1. **References are host-qualified logical refs, not transport URLs.** Form `github:owner/repo/path`
   (today; `gitea:host/owner/repo/path`, `gitlab:...` are added as scheme handlers, not new formats).
   The published index and every co-repo sub-list registration emit this form. Raw CDN URLs are banned
   from the index. (Workflow change: co-repo `release.yml` writes `github:${GITHUB_REPOSITORY}/index.json`.)

2. **No credentials ever live in the index.** Auth is per-user, supplied at fetch time from the user's
   connected host(s). Tokens are short-lived and personal; baking one is impossible and insecure.

3. **Per-ref resolution order = public first, then authenticated.** For a `github:` ref the app first
   reads the index through GitHub's contents API with **no token** (`Accept: application/vnd.github.raw`,
   conditional GET to respect the 60/hr anonymous budget). A 401/403/404 (private, rate-limited, or
   missing) falls back to the user's authenticated token via the connector. Result:
   - public list/plugin loads for everyone, **no connection required**, CDN-cheap;
   - private list/plugin loads for users the developer has granted access to, via their own token;
   - the same index entry serves both, with no per-plugin flag.

4. **A ref the user cannot fetch is dropped with a classified, surfaced reason, never silently and
   never fatally to the rest of the catalog.** `RegistryFetchError(reason, message)` carries one of
   `auth` (sign in) / `notfound` (gone or no access) / `network` / `signature` / `unknown`. The pure
   resolver records a `SourceFailure {url, reason, message}` per failed source (alongside the existing
   isolated-failure `drops`), `CatalogResult.failures` carries them out, and `SourceRow` gains
   `reason` + the human `error` so the Repositories pane shows, e.g., "Sign in to GitHub in Settings >
   Git Host to load this private list" rather than a stack.

5. **Trust and signature are independent of visibility.** Private is not more trusted, public is not
   less. The deferred GPG check (ADR-0009/0012) pins by signing key regardless of transport.

6. **Host extensibility:** a new host = a new scheme handler with its (public, authenticated) pair.
   The ref format and index shape do not change.

## Consequences

- A fresh user with no GitHub connection sees the full public catalog. A private list shows an
  actionable "sign in" / "no access" row instead of vanishing or breaking the store.
- The official `main-index` keeps working while private (anonymous 404 -> authenticated fallback) and
  will load with zero connection once it goes public (AGPL) -- the planned end state, which also makes
  testers free of org seats.
- Implementation: `main/registry.ts` `fetchGitHubPublic` (anonymous, cached) -> `fetchGitHubAuthorized`
  (token) via `resolveGitHubIndex`; HTTP/disk fetchers throw classified `RegistryFetchError`. Pure
  capture + surfacing in `main/registry-resolve.ts` (`SourceFailureReason`, `RegistryFetchError`,
  `SourceFailure`, `CatalogResult.failures`, `SourceRow.reason`, `failedRow`). Renderer `SourceRow`
  mirrors `reason`.

## Alternatives considered

- **Keep raw URLs, translate to the API on 404.** Rejected: raw URLs are inherently public-oriented and
  branch-coupled (`/main/`); the host-qualified ref is branch-agnostic (default branch) and uniform.
- **Always authenticate `github:` refs.** Rejected: forces every user to connect a git host just to
  browse public plugins -- the exact friction Bespok3d exists to remove.
- **A per-entry `visibility: public|private` flag in the index.** Rejected: redundant. The fetch order
  discovers visibility for free, and a flag would drift from reality the moment a repo's visibility flips.

Related: ADR-0012 (federated index), ADR-0009 (signing tiers, deferred), ADR-0015 (git host auth).
