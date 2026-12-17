# Deferred: formal definitions and versioning for all bespok3d protocols and shared data structures

**Status:** Parked, agreed to do in a later pass (not now).
**Date parked:** 2026-06-15

## Why this is here

[ADR-0037](../adr/0037-daemon-orchestrates-jinni-actuates.md) (daemon orchestrates, jinni actuates) makes the daemon and jinni talk over a versioned wire
protocol, and that surfaced a broader, standing need: bespok3d has several boundaries carrying shared
data structures that are today defined ad hoc and mostly unversioned. We should give every one of
them a formal, single-source definition and a version, so a drift or a skew fails loudly instead of
misbehaving silently. This is recorded now and tackled in a dedicated pass once the situation is more
stable and clear, rather than rediscovered later.

## The boundaries this covers (at least)

- **Daemon <-> jinni** (new, ADR-0037): the request/result message set and its version handshake.
- **App <-> daemon** (HTTP): the `InstallLog` and the rest of the route contracts.
- **App <-> daemon (live feeds)**: the websocket message shapes (`/ws/print-state`,
  `/ws/plugin-log`, `/ws/install-progress`).
- **TS <-> Python** mirrored shapes (e.g. the schema set). The version-string sync symptom is now
  fixed (the daemon and jinni versions are both single-sourced now); the broader
  hand-mirrored-shape problem remains.
- **The on-disk records** bespok3d writes and replays (capabilities, install provenance, the
  declarative wiring/undo record that ADR-0037 makes the escape hatch depend on).

## What "done" looks like (to decide in the pass, not prescribed here)

A single source of truth per shape (declared once, imported or generated, never hand-mirrored), an
explicit version on each protocol, and a gate test that fails when the two sides of any boundary
diverge. Aligns with the macro rule "single source of truth across every boundary" in
the project's engineering rules.
