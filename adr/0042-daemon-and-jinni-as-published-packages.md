# ADR-0042: The daemon and the jinni ship as published packages (reverses the index-registration deferral)

**Status:** Accepted (decided by the maintainer, 2026-08-10)

**Date:** 2026-08-10

## Context

The daemon has been packable as a `.b3` since ADR-0041 made b3-builder the build system, and its release
workflow already packs and signs one. What it does not do is register the result in the published index:
`daemon/.github/workflows/release.yml:12-15` carries a comment deferring that, on the argument that a
browsable store card offers an install path the daemon does not have.

That argument does not survive contact with how the store works. The store is per printer. A card is
only ever rendered against a printer the app is already talking to, and the app can only be talking to a
printer that is enrolled, which by definition already has a daemon on it. So a daemon card can offer
Update and nothing else. The install path the deferral was worried about cannot be reached.

A second line reads like a contradiction and is not. the package-format spec calls the base layer a
platform precondition rather than a store plugin. That stays true, because there are two copies of the
daemon and they do two different jobs:

| Copy | Job | Code path |
| --- | --- | --- |
| Bundled inside the app as a resource | The platform precondition: what the adapter bootstraps over SSH at enrollment, before any plugin pipeline exists | Adapter deploy over SSH |
| The atom in the published index | The update channel: what tells an already-enrolled printer a newer daemon exists, and delivers it | The normal package install pipeline |

Two jobs, two code paths. Publishing the second does not turn the first into a store plugin.

The jinni has the same shape and the same gap: it is deployed today only as an app resource, so its only
update channel is an app release.

The following rulings already settle their own questions and are cited here rather than restated:
ADR-0030:17-26 (the daemon is plugin zero, adapter-bootstrapped over SSH), ADR-0036:23-25 and :37-39 (no
exception from the wheel bake; the daemon is named as the exemplar that obeys), ADR-0037:170-171 (daemon
and jinni update separately, an incompatible peer refused with a clear path), the package-format spec
(an absent signature installs at `unknown`, a present but invalid one is a hard refusal), ADR-0041:88
(the daemon is the first consumer of b3-builder).

## Decision

1. **The daemon is a normal atom in the published index.** Store card shown, category `system`. The
   deferral comment at `release.yml:12-15` is removed with the change that registers it.
2. **The jinni ships the same way**, as one published package per adapter. The packaging split, one
   package carrying both halves rather than one per half, is settled in the jinni package spec with its
   reasoning.
3. **The bundled copy remains the precondition.** Nothing about enrollment changes. The index copy is an
   update channel only, and the package-format spec stands as written.
4. **The two halves declare compatibility with each other by floor, not by range.** The contract is in
   the daemon-jinni compatibility spec.
5. **Git stays read-only for the whole Effort.** Every Stage leaves its work in the working tree; the
   maintainer commits.

## Consequences

- A printer that is enrolled and behind gets an in-app Update for the daemon, without an app release.
- The daemon's deployed file list stops being hand-mirrored in three places and collapses to the `.b3`
  payload. The system map carries the row for that contract, marked as a gap until the Stage that
  closes it.
- An incompatible daemon and jinni pair becomes a refusal with a version in the message, on the install
  path and at runtime, instead of a wire-format mismatch that says "update the adapter" with no number
  in it.
- The published index gains two atoms, not one per half.
