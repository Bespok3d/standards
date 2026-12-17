# ADR-0031: File instrumentation (install-time baseline, carried diff, applied on-printer)

**Status:** Accepted (amended by ADR-0043)  
**Date:** 2026-05-29

> **Note, 2026-08-30.** The baseline machinery this ADR defines is unchanged. Three amendments to
> what surrounds it.
>
> **`conflict_resolutions` has no runtime reader.** The firmware-drift case this ADR routes through
> it is served by the variant matrix instead: one fragment per firmware release shape in the
> `variants` array on the `instrument` entry, matched on `when.fw_min` against the facts the jinni
> reports, first match wins. A release no fragment fits is a refusal, never a wrong fragment.
>
> **Who may carry a `klipper-source` entry: the base layer of that device family, and nothing else
> (ADR-0043).** That is a publishing rule, enforced where plugins get published. It is NOT refused at
> resolve time: the daemon does not check it and never asks the printer to police it (owner,
> 2026-08-22). The cross-plugin contention this ADR anticipated is obsolete under it, because one file
> has one owner.
>
> Single ownership is what makes the baseline machinery correct: `derive_stock` reverse-applies one
> plugin's own fragments, so a second owner of the same file would capture already patched text as its
> baseline.
>
> **A fragment that stops applying is fixed in the open.** A user whose printer took a firmware
> release the fragment no longer fits works the new fragment out with the dev tools and lands it as a
> PR on the base plugin that owns the file. Nothing is resolved on the printer.

## Context

Some plugins must modify a pre-existing system file rather than place a new one: the rfid plugin
changes the stock `fm175xx_reader.py` and `filament_detect.py`; spoolman touches `printer.cfg` and
`moonraker.conf`. ADR-0010 models this as a patch entry naming a target path and a `.patch`,
applied in place with a pre-patch checksum for reversal. ADR-0014 defines `conflict_resolutions`
but never says WHERE patching happens. Under the carrier model (ADR-0026) and the wipe invariant
(ADR-0028), an in-place edit to a system file is an escape, and restore must be clean and accurate
per printer.

## Decision

**Carry a diff, not a modified file.** A plugin ships a unified diff against a logically-named
instrumentation target (`klipper-extra:fm175xx_reader.py`, per ADR-0026, not a raw path). Carrying
the diff (rather than a prebuilt modified file) is drift-tolerant and yields a true per-printer
baseline.

**Apply on the printer.** Application happens on the printer (daemon via adapter), not on the
user's machine, so everything stays close and deactivate/uninstall stay clean (the clarification
that pins ADR-0014's open question). At install the adapter:

1. copies the printer's REAL current target into the plugin dir as the pristine baseline,
2. applies the carried diff to produce the modified copy, also in the plugin dir,
3. realizes the modified copy into effect.

Realization and restore are adapter-defined (ADR-0029): U1 symlinks the modified copy over the
base file under the overlay, and restore is dropping that link; a copy-based adapter backs up and
overwrites, and restore puts the baseline back. Because realization lands inside the wipe targets,
an overlay wipe reverts all instrumentation automatically (ADR-0028).

**Conflict loop (drift).** If the carried diff does not apply cleanly (e.g. firmware drift) and no
signed `conflict_resolutions` entry matches (ADR-0014), the daemon ships the target plus diff
context to the client; the client opens the snap-diff UI (the patch-snap devtool); the user solves
the positioning; the client writes the resolution entry and sends it back **under the client's
authority** (signed/authorized per ADR-0016); and the client offers to open a PR with the
resolution directly to the plugin's repo, feeding the ADR-0014 contribution path. The patch-snap
devtool thus has two uses: authoring the diff, and resolving drift at install time.

## Consequences

- Instrumentation is carrier-confined and wipe-revertible; no system file is edited outside the
  wipe targets.
- ADR-0014 stands; this ADR pins WHERE (on-printer) and adds the snap-UI resolution and PR loop.
- ADR-0010's pre-patch checksum and in-place reversal are subsumed by "keep the pristine baseline
  in the plugin dir; adapter restores from it."
- File instrumentation requires the adapter to advertise the gating capability (e.g. `overlay`),
  per ADR-0026; adapters without it cannot accept instrumentation manifests.
