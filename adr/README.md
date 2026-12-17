# Architecture Decision Records

These are the decisions that shape Bespok3d: what the system promises, where each job lives, and
which lines a plugin, an adapter or a pull request must not cross. When a review says "this breaks
ADR-0028", this is where ADR-0028 lives.

One file per decision. A record is immutable once accepted: if a decision changes, a new ADR
supersedes it, and the old one stays here to explain what changed and why. Read a record together
with the ones that amend or supersede it.

## Status values

- **Accepted** - in effect.
- **Superseded by ADR-NNNN** - replaced by a later decision; kept for the history.

Only accepted (and superseded) decisions are published here. Proposals are drafted and argued
privately until they are accepted, then they land here. That is why the numbering has gaps, and why
a record can mention an ADR you cannot find in this folder (0038, 0044 and 0046 today): those are
still proposals.

## Where to start

If you write plugins, these are the ones your pull request will be checked against first:

- [ADR-0010](0010-b3-package-format.md) - the `.b3` package: a signed manifest, declarative only.
- [ADR-0026](0026-intent-not-mechanism.md) - the manifest says what you want, never how to do it.
- [ADR-0027](0027-service-model.md) - services, selectors and exclusive slots.
- [ADR-0028](0028-wipe-invariant-lifecycle.md) - removing a plugin leaves the printer as if it was never there.
- [ADR-0022](0022-release-channels.md) - release channels.
- [ADR-0036](0036-plugin-python-dependencies.md) - Python dependencies, baked by CI.
- [ADR-0043](0043-base-layer-owns-patching.md) - only the base layer touches the manufacturer's files.
- [ADR-0045](0045-common-ground-of-last-resort.md) - when two plugins want the same thing, the shared door is built together.

The [agent skills](../agent-skills/) folder has a skill that runs these checks on your own plugin
before you open the pull request.

## Disagreeing with a decision

You are welcome to. Open an issue in this repo, or come and talk about it on
[Discord](https://discord.gg/ErHMzNCHrE). A good case changes a decision through a new ADR, never
by editing an accepted one.

## Index

| ADR | Title | Status |
| --- | --- | --- |
| [0001](0001-stock-firmware-only.md) | Stock firmware only - no flashing | Accepted |
| [0002](0002-daemon-not-moonraker.md) | Runtime transport is the Bespok3d daemon, not Moonraker | Accepted |
| [0003](0003-persistent-storage-root.md) | All Bespok3d data lives in persistent storage | Accepted |
| [0004](0004-stow-like-plugin-layout.md) | Stow-like canonical source with symlinks | Accepted |
| [0005](0005-boot-hook-via-existing-scripts.md) | Boot hook by patching existing init scripts | Accepted |
| [0006](0006-adapter-pattern.md) | Printer differences absorbed by adapters, not core | Accepted |
| [0007](0007-plugin-adapter-config-split.md) | Plugin config split: portable vs adapter-specific | Accepted |
| [0008](0008-flat-peer-topology.md) | Flat peer daemon topology - no hub-and-spoke | Accepted |
| [0009](0009-gpg-signing.md) | GPG for package signing and identity | Accepted |
| [0010](0010-b3-package-format.md) | `.b3` package format - zip, signed manifest, declarative-only | Accepted |
| [0011](0011-github-releases-distribution.md) | GitHub releases as the distribution channel | Accepted |
| [0012](0012-federated-registry.md) | Federated registry - lists of lists, no central server | Accepted |
| [0013](0013-publisher-enrollment.md) | Publisher enrollment via GitHub-hosted public keys | Accepted |
| [0014](0014-conflict-resolutions.md) | Manifest-embedded conflict resolutions | Accepted |
| [0015](0015-github-oauth.md) | GitHub OAuth Device Flow for publisher operations | Accepted |
| [0016](0016-printer-keypair-mutual-auth.md) | Printer keypair and mutual authentication | Accepted |
| [0017](0017-b3p-airgap-bundle.md) | `.b3p` airgap bundle format | Accepted |
| [0018](0018-daemon-wire-protocol.md) | Daemon wire protocol - HTTPS + GPG application auth | Accepted |
| [0019](0019-client-framework.md) | Client framework: Electron + React, Tauri deferred | Accepted |
| [0020](0020-daemon-language.md) | Daemon language: Python | Accepted |
| [0021](0021-app-distribution-autoupdate.md) | Client app distribution via GitHub releases + auto-update | Accepted |
| [0022](0022-release-channels.md) | Release channels: LTS, stable, RC, testing, experiment | Accepted |
| [0023](0023-b3d-url-protocol.md) | `b3d://` custom URL protocol | Accepted |
| [0024](0024-deactivate-reactivate.md) | Deactivate / reactivate: soft-disable without teardown | Superseded by ADR-0028 |
| [0025](0025-full-uninstall.md) | Full uninstall: two-phase daemon + SSH teardown | Superseded by ADR-0028 |
| [0026](0026-intent-not-mechanism.md) | Manifest declares intent, not mechanism | Accepted |
| [0027](0027-service-model.md) | Service model: selectors, cardinality, exclusive slots | Accepted |
| [0028](0028-wipe-invariant-lifecycle.md) | Wipe-invariant lifecycle (supersedes 0024, 0025) | Accepted |
| [0029](0029-adapter-action-contract.md) | Adapter action contract and service hooks | Accepted |
| [0030](0030-daemon-as-plugin.md) | Daemon is plugin #0, adapter-bootstrapped | Accepted |
| [0031](0031-file-instrumentation.md) | File instrumentation: baseline, carried diff, on-printer | Accepted |
| [0032](0032-build-attestation-and-genuineness.md) | Build attestation, copycat threat model, genuineness signal | Accepted |
| [0033](0033-progressive-disclosure-ux.md) | Progressive disclosure UX in three layers | Accepted |
| [0034](0034-sideloaded-local-packages.md) | Sideloaded local packages (user-managed local source) | Accepted |
| [0035](0035-registry-resolution-contract.md) | Registry resolution: public-first, auth-fallback, classified failures | Accepted |
| [0036](0036-plugin-python-dependencies.md) | Declarative Python dependencies for plugins (per-plugin venv + vendoring) | Accepted |
| [0037](0037-daemon-orchestrates-jinni-actuates.md) | Daemon orchestrates, jinni actuates (live-process jinni over UDS) | Accepted |
| [0039](0039-kernel-module-plugins.md) | Kernel modules as a plugin artifact class (place + s05 loader, jinni actuates) | Accepted |
| [0040](0040-constrained-board-resource-policy.md) | Constrained-board resource policy (OOM detection shipped, prevention deferred) | Accepted |
| [0041](0041-b3-builder-repo.md) | b3-builder: the plugin build system as its own publisher-facing repo (revises ADR-0038 Layer 3) | Accepted |
| [0042](0042-daemon-and-jinni-as-published-packages.md) | Daemon and jinni ship as published packages (reverses the index-registration deferral) | Accepted |
| [0043](0043-base-layer-owns-patching.md) | The base layer owns patching the manufacturer's code (one owner per stock file, amends ADR-0014 and ADR-0031) | Accepted |
| [0045](0045-common-ground-of-last-resort.md) | The Bespok3d Organisation is the common ground of last resort | Accepted |
