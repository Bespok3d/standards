# ADR-0001: Stock firmware only - no flashing

**Status:** Accepted  
**Date:** 2026-05-19

## Context

Every existing Klipper customisation system for consumer printers (e.g. an
overlay-based custom firmware build for the Snapmaker U1) requires the user to flash a custom firmware
image. This creates several barriers:

- The dev cycle is long: every change means rebuilding the whole image and reflashing the
  printer, far more than a few minutes
- Flashing carries brick risk and voids warranty for many users
- Community contributions require access to the build system
- OEM updates require rebuilding and reflashing from scratch

## Decision

Bespok3d must work on stock firmware, exactly as the manufacturer shipped it.
No custom builds. No flashing. No firmware modifications of any kind.

Everything Bespok3d does is layered on top of the running system via SSH at install time:
files written to persistent storage, init scripts patched, Klipper and Moonraker config
extended via includes.

## Consequences

- Zero brick risk for users
- Works immediately after an OTA firmware update (re-run install scripts)
- Forces creative solutions for problems that custom firmware would solve trivially
  (see ADR-0005 for the boot hook problem this creates)
- Bespok3d cannot change things that stock firmware actively prevents
