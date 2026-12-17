# ADR-0029: Adapter action contract and service hooks

**Status:** Accepted  
**Date:** 2026-05-29

## Context

ADR-0006 establishes that adapters absorb printer differences and may ship code, but it does not
define the runtime CONTRACT by which the daemon asks an adapter to realize a manifest action, nor a
uniform way to restart and verify the printer's core services. Today plugins hardcode
`/etc/init.d/S61moonraker restart` in their install steps, which is printer-specific and breaks the
portability ADR-0007 depends on. ADR-0026 makes the manifest declare intent; something must define
the HOW side it dispatches to.

## Decision

**The action contract is the per-verb I/O of the closed vocabulary (ADR-0026).** For each action
verb the daemon dispatches, the adapter provides the realization: place a payload of class X (link
or copy, adapter's choice); instrument a target file with a carried diff plus pristine backup and
restore (ADR-0031); register and wire a managed service; and so on. Defining the vocabulary's
per-verb inputs IS defining this contract.

**Capability flags.** The adapter advertises capability flags (e.g. `overlay`) that gate which
verbs are available on this printer. The daemon refuses a manifest verb the adapter does not
advertise, with a plain "not supported here" rather than a silent partial install.

**Service hooks.** The adapter exposes named hooks for the printer's core services: `klipper`,
`moonraker`, `web`. A plugin declares intent ("restart moonraker after apply"); the adapter
resolves it to the printer-specific command. The general case is **restart, not stop-then-start**:
services tolerate files being added underneath them and only need a reload or restart. The hook
**waits for completion and verifies the service is live** (Klipper and Moonraker via the Moonraker
API) before returning, so the user never opens a half-restarted, wonky UI. This is the proper home
for the health-polling currently embedded ad hoc in the recover path.

**Two runtimes, one adapter.** An adapter ships code for both sides (extending ADR-0006):
app-side (TypeScript) for SSH and bootstrap actions, daemon-side (Python) for on-printer
realization. The same adapter identity covers both surfaces.

## Consequences

- Manifests carry no printer-specific service commands; portability and cross-printer mirroring
  (ADR-0007) improve.
- Restart-with-verify becomes a first-class, reusable behavior instead of per-plugin polling.
- Multiple adapters may realize the same contract by different mechanisms (link vs copy) without
  changing any `.b3`.
- The contract must stay stable across adapters; breaking it breaks every adapter (extends the
  ADR-0006 stability requirement).
- Extends ADR-0006.
