# Protocols

Bespok3d is a handful of programs that talk to each other: the desktop app, the daemon on the
printer, the jinni that does the device work, and the plugins in between. Every place where two of
them meet is a protocol, and every protocol carries shapes both sides must agree on.

This folder is where those protocols get written down: one definition per shape, one version per
protocol, so that a mismatch fails loudly at the door instead of misbehaving quietly on a printer.

## Why now

Two pieces of work make this urgent:

- **A second daemon.** An optional Rust daemon is planned next to the Python one. Two
  implementations of the same protocol only stay in step if the protocol is defined somewhere
  other than inside either of them.
- **Decoupling.** Adapters, plugins and tools are moving out of the app into their own repos and
  release cycles. Once the two sides of a boundary ship separately, the boundary itself has to be
  the contract.

## What is here

| Document | What it covers |
| --- | --- |
| [protocol-definitions-and-versioning.md](protocol-definitions-and-versioning.md) | The list of boundaries that need a formal definition and a version, and what "done" means for each. Written when the work was parked; the reasons above bring it back to the table. |

The protocol definitions themselves land here as they are written. Until then the decisions that
shape them live in the [ADRs](../adr/), above all
[ADR-0018](../adr/0018-daemon-wire-protocol.md) (the daemon wire protocol) and
[ADR-0037](../adr/0037-daemon-orchestrates-jinni-actuates.md) (the daemon and jinni split).

## Rules for a protocol definition

- **One source of truth.** A shape is declared once and imported or generated on each side, never
  copied by hand.
- **An explicit version.** Every protocol says which version it speaks, and a peer that speaks an
  incompatible one is refused with a clear message.
- **A test that fails on drift.** When the two sides of a boundary disagree, a check goes red
  before a printer ever sees it.
