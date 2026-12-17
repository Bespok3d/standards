# ADR-0030: Daemon is plugin #0, adapter-bootstrapped

**Status:** Accepted  
**Date:** 2026-05-29

## Context

The daemon is currently special-cased: enrollment deploys raw Python source to a fixed path and
wires a bespoke autostart script. With the carrier model (ADR-0004 / ADR-0026) and the wipe
invariant (ADR-0028), the daemon has no reason to be different from any other plugin. It is files
that live in `/userdata/bespok3d` and integrate via the adapter. The only genuine difference is
bootstrap: there is no daemon yet to receive a `.b3` over HTTP, so the first one must arrive
another way.

## Decision

**The daemon is a `.b3` plugin: plugin #0.** It lives under `$BESPOK3D/usr/local/plugins/` like
everything else, uses the same logical-destination and `managed-service` vocabulary (ADR-0026), and
gets the same recover/restore lifecycle.

**Bootstrap is the one difference.** Because no daemon exists yet to receive HTTP, the **adapter
(app-side)** unpacks the daemon `.b3` on the user's computer, copies it over SSH, and wires its
init script into the printer's init system (consistent with the boot-hook approach in ADR-0005).
Every subsequent plugin installs through the daemon over HTTP. The installer therefore has two
transports, keyed on "is this plugin #0": adapter-over-SSH for the daemon, daemon-over-HTTP for the
rest.

**Ordering and recovery.** Install ordering puts the daemon first; other plugins may `require` a
`base`/`daemon` service it provides (ADR-0027). OTA recovery reinstalls plugin #0 via the adapter
SSH path, then re-applies the rest via the daemon.

**Runtime.** The daemon runs in the shared bespok3d venv by default (see the venv note on
ADR-0020); it may declare its own venv if it needs isolation.

## Consequences

- One mental model and one lifecycle for everything on the printer. Build attestation (ADR-0032)
  applies to the daemon `.b3` exactly as to any package.
- The current `var/lib/daemon` location moves under `usr/local/plugins`; deploy, recover, and
  repair flows update accordingly (implementation; tracked).
- Pre-installed-daemon printers (shipping with the daemon, no SSH window) cannot use the SSH
  bootstrap; that case is left open and is addressed as the open item in ADR-0032.
- Extends ADR-0002 (daemon is the runtime transport) and ADR-0020 (daemon language).
