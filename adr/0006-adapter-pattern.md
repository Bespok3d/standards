# ADR-0006: Printer differences absorbed by adapters, not core

**Status:** Accepted  
**Date:** 2026-05-19

## Context

Klipper runs on printers from many manufacturers. Filesystem layouts, service names,
partition schemes, hardware capabilities, and init systems differ across models. A
system that hardcodes any of these is a system that only works on one printer.

The alternative - scattering per-printer conditionals through plugin code - produces
unmaintainable code and makes it impossible for a community contributor to add a new
printer without touching files they have no business modifying.

## Decision

All printer-specific knowledge lives in an adapter. The adapter provides:

- Filesystem path variables (`$BESPOK3D`, `$KLIPPER_DIR`, `$KLIPPER_EXTRAS`,
  `$MOONRAKER_DIR`, `$MOONRAKER_COMPONENTS`, `$PRINTER_DATA`, `$DEFAULT_USER`, etc.)
- SSH connection defaults
- Hardware capabilities
- Printer-specific install steps

Core and plugins use the variables. They never hardcode paths or make assumptions about
the underlying system. The `PRINTER_TYPE` environment variable selects the adapter at
install time.

Adapters are the reference implementation scope - the Snapmaker U1 adapter is first.
As the project matures, adapters become separate repos. Anyone adds printer support
without touching core.

## Consequences

- New printer support = write an adapter, nothing else
- Plugin code is genuinely portable across printers
- The adapter interface/contract must be kept stable - breaking it breaks all adapters
- `PRINTER_TYPE` must be set for every install script invocation (enforced by `ssh_init`)
