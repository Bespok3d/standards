# ADR-0013: Publisher enrollment via GitHub-hosted public keys

**Status:** Accepted  
**Date:** 2026-05-21

## Context

ADR-0009 established GPG signing and trust tiers. This ADR defines four tiers -
unknown / community / Bespok3d org / manufacturer - specifies how each is earned, and
defines the trust display colors used throughout the app. The "community" tier requires
a verifiable identity link - something that lets Bespok3d say "this key belongs to
@username on GitHub" rather than just "this key exists." The options were:

- **Bespok3d-operated key server**: the project maintains a registry of publisher
  identities. Requires a server, requires the project to gate enrollment, directly
  contradicts the no-central-server and no-gatekeeping principles.

- **Standard GPG keyservers** (keys.openpgp.org, etc.): established infrastructure,
  no project involvement needed. But keyservers give no GitHub identity link - a key
  found there is still "unknown" in the sense that you cannot confirm it belongs to a
  specific GitHub account.

- **GitHub as the PKI**: publishers self-host their public key in a GitHub repo under
  a known convention. The presence of the key in that repo proves control of the GitHub
  account (GitHub enforces authentication). No server needed; GitHub's API is the
  lookup mechanism.

## Decision

To enroll as a verifiable publisher:

1. In the app: Settings → Publisher → Generate Key. The app generates the keypair
   locally - the private key never leaves the device.
2. In the app: Settings → Publisher → Connect GitHub (triggers the Device Flow from
   ADR-0015 if the account is not already connected).
3. In the app: Settings → Publisher → Publish Key. The app creates the
   `bespok3d-publisher` repo if it does not exist and uploads the key inside a
   directory named after its fingerprint: `keys/{fingerprint}/key.asc`.

The app provides a "Become a publisher" shortcut that sequences all three steps,
handling GitHub linking automatically if needed.

That is the complete enrollment. No approval process, no waiting period.

**Repository layout.** Each key gets its own directory rather than a flat file at the
repo root. The layout is:

```text
bespok3d-publisher/
  README.md            ← auto-maintained table: key name · published date · dir link
  keys/
    {fingerprint}/
      key.asc          ← armored public key
```

A directory-per-key design was chosen over flat `{fingerprint}.asc` files so that
future material (revocation certificates, transition statements, per-key metadata) can
be added without changing the lookup convention. The lookup path `keys/{fingerprint}/`
is stable regardless of what else accumulates inside it.

The README is rebuilt automatically by the app whenever a key is published or
unpublished, keeping the human-readable index in sync without requiring a separate
maintenance step.

When Bespok3d encounters a package signed by an unknown fingerprint, it constructs
the lookup URL from the fingerprint and fetches from GitHub's API:

```text
GET /repos/{github_username}/bespok3d-publisher/contents/keys/{fingerprint}/key.asc
```

If the file exists, the signing key is linked to that GitHub identity → **community
tier** (blue). The `github_username` → fingerprint mapping is embedded in the
`index.json` registry entry for each package (the list maintainer resolves it when
curating the list; Bespok3d does not need to discover it from scratch on each install).

**Bespok3d org tier** (green) requires the fingerprint to appear in the public
`bespok3d-org/bespok3d-trusted-publishers` GitHub repo. Enrollment is by opening an
issue on that repo; the Bespok3d org team adds it by merging a pull request. The repo's
issues are the public record of additions and removals. The app ships a signed snapshot
of this list and refreshes it on update.

**Manufacturer tier** (magenta) works identically but through a separate
`bespok3d-org/bespok3d-trusted-manufacturers` repo. A manufacturer submits their key
fingerprint and gets reviewed by the Bespok3d org. The criteria: the adapter is
maintained and tested on real hardware. Manufacturers who actively support the project
(hardware donations, contributions) are prioritized in review. The manufacturer badge
means "this registry is from a verified hardware manufacturer." It is a trust signal,
not a prerequisite.

**Key banning.** As a last resort against deliberate abuse, the Bespok3d org maintains
a `bespok3d-org/bespok3d-banned-keys` repo. Every entry must include a written
explanation of why the key was banned. Banned keys are flagged in the app with a red
danger indicator - the only context where red is used in the trust UI. Bans are final;
no appeal process exists. This is the one draconian measure in the system, reserved
for cases of deliberate harm, not bad packages or disputed quality.

**Trust scoring** is emergent from local data and does not require a server:

- GPG web-of-trust cross-signatures between known keys accumulate as packages are
  installed
- Package graph depth: a key that signs packages which are dependencies of other
  trusted packages is more embedded in the community
- Conflict resolution contributions: a key that has contributed signed resolutions
  accepted into other packages is a signal of engagement

These signals are computed locally from manifest data the client has already
downloaded. Two clients with the same installed packages converge on the same scores
independently.

## Consequences

- Anyone can become a verifiable "community" publisher immediately, with no approval
- GitHub is the identity anchor; a GitHub account breach could allow key impersonation
  - this is an accepted risk, consistent with the project's philosophy that identity
  confidence is not safety
- Publishers without a GitHub account cannot reach community tier; they remain unknown
  (yellow) - the GitHub requirement is intentional and the bar is low
- The Bespok3d project cannot deplatform a community publisher by revoking enrollment;
  it can only remove them from curated lists
- GitHub account deletion or repo deletion removes the identity link; packages signed by
  that key drop back to unknown tier
- The lookup convention (`bespok3d-publisher/keys/{fingerprint}/key.asc`) is simple
  enough to implement without any Bespok3d infrastructure - a publisher can be verified
  by anyone who knows the convention

---

## Update (2026-05-29): identity ties to `user@githost/item`

The canonical package identity `user@githost/item` (ADR-0023) names the publisher as
`user@githost`. That segment is exactly the GitHub account whose `bespok3d-publisher` repo hosts
the key under the convention above, so resolving a package's publisher to its public key follows
directly from the identity. `githost` generalizes the anchor beyond GitHub (e.g. Gitea, per the
existing git-host support); the lookup convention is the same shape on any host.
