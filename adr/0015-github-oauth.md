# ADR-0015: GitHub OAuth (Device Flow) for publisher operations

**Status:** Accepted; amended 2026-06-02 (scope `public_repo` -> `repo`)  
**Date:** 2026-05-21

## Amendment (2026-06-02): scope is now `repo`, private repos are accessed

The original decision scoped the device flow to `public_repo` and stated "private repos are
never accessed." That no longer holds. The private-tester milestone distributes the index,
plugins, the adapter, and the daemon from **private** GitHub repos (testers are invited as
collaborators), so the app must read private repositories and, later, publish to them. The
device-flow scope is therefore bumped to **`repo`** (full: private read plus the write the
publish flow will use). This is a one-string change (`git-host/github.ts` `beginConnect`)
and `createRepo` gained an `isPrivate` flag so tester repos are created private.

A token minted under the old `public_repo` scope does not gain `repo` automatically; the app
detects this (`gitHubMissingRepoScope`, from the token's `X-OAuth-Scopes`) and prompts a
reconnect. When the project later goes public, the scope can be narrowed again if desired.
The body below is the original decision, kept for context; where it says `public_repo`, read
`repo`.

## Context

Several operations in the client app require authenticated access to GitHub:

- Publishing a public signing key to the user's `bespok3d-publisher` repo (establishing
  community tier identity - see ADR-0013)
- Revoking or deleting a published key
- Creating a GitHub release and uploading a `.b3` package as a release asset
- Updating a registry index (`index.json`) in a repo the user controls

These are GitHub API operations that require a GitHub OAuth token with repo-level scope.
The client app is a desktop/mobile application, not a web service - there is no server
to handle an OAuth callback URL.

Options considered:

- **Personal Access Token (PAT), user-generated**: the user creates a token manually in
  GitHub settings and pastes it into the app. Works, but the setup friction is high and
  token scope management is confusing to non-developers. Poor UX for the target audience.

- **GitHub App**: a GitHub App can be installed on a user's account and issues
  installation tokens. Requires Bespok3d to register and maintain a GitHub App - adds a
  managed credential and a central identity for the project. Overkill for what is
  essentially file management in the user's own repos.

- **OAuth Device Flow**: the app requests a device code, shows the user a URL and a
  code, and polls until the user authorizes on GitHub. No callback URL needed, no server
  involved. The standard for CLI and desktop apps. Selected.

## Decision

The client app authenticates with GitHub using the **OAuth Device Flow**
(RFC 8628 / GitHub Device Flow). The flow:

1. App requests a device code from GitHub (`POST /login/device/code`, scope: `public_repo`)
2. App displays the user code and opens `github.com/login/device` in the browser
3. App polls `POST /login/oauth/access_token` until authorization is granted or expires
4. App stores the resulting token in the OS keychain (macOS Keychain, Windows Credential
   Manager, Linux Secret Service / keyring)

The stored token is used for all subsequent GitHub API calls. It is never sent to any
Bespok3d server - the app calls GitHub's API directly.

**Required OAuth scope: `public_repo`**

This grants access to public repositories only: creating releases, uploading assets,
and managing file contents (create, update, delete) in public repos. It is the minimum
scope needed for all publisher operations. Private repos are never accessed.

**Token lifecycle:** The token has no expiration unless the user revokes it in GitHub
settings or the app initiates a logout (which deletes the token from the keychain and
triggers revocation via `DELETE /applications/{client_id}/token`).

## Consequences

- No Bespok3d server or infrastructure required for authentication
- Users authorize once and the app handles everything from there
- Token is stored in the OS-native credential store - the same place password managers
  and other trusted apps use; it is not stored in plain text
- The Bespok3d GitHub OAuth App must be registered (one-time, by the project) to obtain
  a `client_id` - this `client_id` is public and baked into the client binary; it is
  not a secret
- `public_repo` is a broad scope (all public repos the user owns); the UI should be
  clear about what the app will and will not access - only `bespok3d-publisher` for key
  management, only the specific package repo for releases
- If GitHub is unavailable, publisher operations are unavailable - this is acceptable
  given the same GitHub dependency already applies to distribution (ADR-0011)
- Users without a GitHub account cannot use publisher features; they remain on the
  receiving end of the ecosystem (install only)
