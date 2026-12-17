# ADR-0022 - Release channels

**Status:** Accepted

---

## Context

A single "latest stable" version is not enough for a plugin ecosystem. Different users
have different risk tolerances and different needs:

- A print farm operator wants only proven releases with conservative update cadence
- A home user wants current stable releases without thinking about it
- A developer working on a plugin wants to test against the next release candidate
- A contributor wants to experiment with alpha features

The channel system communicates stability expectations without requiring the user to
read release notes for every update.

---

## Decision

Every versioned artifact - the Bespok3d app, plugins, printer adapters - belongs to
one of five release channels:

| Channel | Tag convention | Stability expectation |
| --- | --- | --- |
| `lts` | `v1.2.3-lts` | Long-term support; only security and critical bug fixes |
| `stable` | `v1.2.3` | Normal stable release; default for most users |
| `rc` | `v1.2.3-rc.1` | Release candidate; feature-complete, final testing |
| `testing` | `v1.2.3-beta.1` | Beta; active testing, significant issues possible |
| `experiment` | `v1.2.3-alpha.1` | Alpha/experimental; breaking changes expected |

**Default channels:** `lts` and `stable`. A fresh install shows only these.

**Opt-in channels:** `rc`, `testing`, and `experiment` require the user to explicitly
enable them in Settings → Update Channels. Opt-in can be global (all plugins) or
per-plugin. Enabling a channel for one plugin does not affect others.

**The app follows the same rules as plugins.** A user on stable will never be
auto-updated to an RC app build. A user who enabled `rc` gets RC app builds and RC
plugin builds within their subscribed plugins.

**Channel is declared via tag naming convention and GitHub release type:**

- Stable and LTS: full GitHub releases (not pre-release); tag suffix distinguishes LTS
- RC, testing, experiment: GitHub pre-releases; tag suffix identifies the channel

The registry `index.json` may annotate entries with `"channel": "stable"` for
client-side filtering without requiring a per-release API call.

**`0.x.x` is implicitly `experiment`** regardless of tag - pre-1.0 means unstable.
The client treats all 0.x.x versions as experiment-channel and does not auto-update
them even if the experiment channel is enabled.

---

## Consequences

- Users who want stability get it without configuration; users who want early access
  opt in explicitly
- Plugin authors declare channel intent through tag naming - no manifest field needed
- The app itself obeys channel constraints for its own updates (dogfooding)
- LTS plugins require the maintainer to commit to a longer support window; this is a
  social convention, not enforced by tooling
- Registry curators may choose to list only stable/LTS entries in their `index.json`
  by convention; the channel field is informational, not a gate
