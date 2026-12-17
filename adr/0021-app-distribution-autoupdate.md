# ADR-0021 - Client app distribution and auto-update

**Status:** Accepted; amended 2026-06-02 (private-repo auto-update for the tester milestone)

## Amendment (2026-06-02): in-app auto-update against the PRIVATE app repo

For the private-tester milestone the app itself ships from a private GitHub repo. In-app
auto-update runs from day one against that repo using `electron-updater`'s github provider
with `private: true`, authenticated by the same keychain GitHub token the device flow stores
(scope `repo`, see ADR-0015 amendment). The first install is delivered out-of-band (a direct
download link); every release after that auto-updates. It is config-gated: `startAutoUpdates`
(`main/app-update.ts`) is a no-op until an app repo is set in settings (`appUpdateRepo`), and
the feed is built by the pure `autoUpdateFeed` (`main/app-update-feed.ts`). A single "update
available" notification for now; the tiered MAJOR/MINOR changelog UX below is deferred. The
daemon/adapter OTA path (fetch a newer release asset, then SSH-deploy) is consistent with this
ADR's "daemon is just another package" stance.

---

## Context

The Bespok3d client app needs a distribution channel and an update mechanism. The
app must reach users on macOS, Windows, and Linux, update itself without user friction,
and do so without requiring Bespok3d to operate distribution infrastructure.

---

## Decision

**Distribution via GitHub releases.** The client app is distributed as GitHub release
assets - the same model used for plugin packages (ADR-0011). Bespok3d eats its own
dog food. Release assets: platform-specific installers (`.dmg` for macOS,
`.exe`/`.msi` for Windows).

**Versioning follows semver** - the same convention as plugins.
The app version communicates the same semantics: PATCH for bug fixes, MINOR for new
features, MAJOR for breaking changes (e.g. a daemon protocol version bump that
requires a paired daemon update).

**Auto-update via electron-updater / electron-builder.** The app checks for new
releases on launch and periodically. When a new version is available:

- PATCH: downloads and applies silently on next restart; user sees a "restart to
  update" prompt
- MINOR: shows a brief changelog; user confirms; applies on next restart
- MAJOR: presents the full changelog and any required actions before applying

The update check hits the GitHub releases API - no Bespok3d server required.

**Daemon update.** The on-printer daemon is treated as any other installed package:
it ships as a `bespok3d-daemon` package, versioned with semver, distributed via GitHub
releases, and updated through the same package install machinery it provides. Bespok3d
eats its own dog food. The only special case is that a daemon MAJOR version bump
(breaking protocol change) must be paired with a matching app MAJOR bump - the semver
signal is the coordination mechanism.

---

## Consequences

- No distribution infrastructure to operate - GitHub handles storage and delivery
- The same trust model as plugin packages: releases are associated with the
  Bespok3d org GPG key
- Auto-update works out of the box with electron-builder; no custom update server
- Daemon updates are decoupled from app updates - this is intentional, since the
  daemon lives on the printer and the app lives on the user's machine

---

## Rejected alternatives

**Custom update server.** Adds operational overhead and a dependency. GitHub releases
gives the same result without the cost.

**Manual updates only.** Unacceptable UX. Users should not have to think about app
versions.

**App Store distribution as primary channel.** Sandboxing restrictions conflict with
the SSH bootstrap flow and GPG key management. Not excluded as a secondary channel -
App Store presence improves discoverability for less technical users. Revisit when
the manufacturer pre-install path (no SSH needed) reduces the sandboxing tension.
Not a priority for MVP.
