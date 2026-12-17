# ADR-0020 - Daemon language: Python

**Status:** Accepted

---

## Context

The on-printer daemon handles package install/update/uninstall, key-based auth, USB
airgap detection, and fleet capabilities. It runs on Klipper printers - ARM hardware
with constrained resources and a pre-existing software stack.

The daemon must:

- Run without installing a new runtime (the printer ships with a fixed firmware)
- Handle concurrent requests without ever blocking the print job - the printer's job is
  to print; everything the daemon does is secondary
- Perform Ed25519 signing and verification
- Be maintainable by the same community that writes Klipper extras
- Be extensible by printer adapters - adapter Python modules loaded at daemon startup
  can implement printer-specific behaviors without modifying daemon core

---

## Decision

**Python.**

Python is already present on every Klipper printer - it is how Klipper itself runs.
No cross-compilation, no extra runtime to install, no firmware modification required
to deploy the daemon.

The 3D printing community is Python-fluent. Klipper extras are Python. Moonraker
components are Python. Keeping the daemon in Python lowers the bar for community
contributions and bug reports significantly.

**Async I/O throughout.** The daemon uses `asyncio` - never blocking the event loop.
HTTP server via `aiohttp` or FastAPI (decision at implementation time). The "never
block" rule is absolute: a daemon that can hang a print job is a broken daemon, no
matter what it was doing. Every operation that could take meaningful time - file I/O,
package verification, network calls - is async.

**GPG operations** via the `cryptography` library. Ed25519 key generation, signing,
and verification are fast in Python on ARM - on the order of 0.1ms per operation.
The 80ms RSA-4096 concern (see ADR-0018) is why Ed25519 was chosen; Python adds no
meaningful overhead to Ed25519.

This decision applies to the daemon only. The client app uses a different stack
(ADR-0019 - Electron + React). Python is not suitable for a native desktop shell.

---

## Consequences

- No additional runtime to install or cross-compile for any Klipper printer
- Daemon code is readable and modifiable by the Klipper community
- Adapter Python modules (see ADR-0006, the printer adapter model) use
  the same language as the daemon - no language boundary at the adapter interface
- Performance is sufficient: the daemon is largely idle during prints; operations
  that are not (installs) are blocked while printing (ADR-0018)

---

## Rejected alternatives

**Go.** Cross-compilation is straightforward, binary is self-contained. But it
requires cross-compiling for each target architecture, and the 3D printing community
does not write Go. Community contribution would require learning a new language.

**Rust.** Same cross-compilation concern, steeper learning curve. The safety
guarantees are valuable but not the bottleneck for a daemon that is mostly idle.

**Node.js.** Would be the language preference - it is a genuinely better fit than
Python for event-driven async work. But it is not present on Klipper printers (deploying
a runtime defeats the zero-install requirement), and the 3D printing community does not
write Node. Lowering the contribution bar trumps language preference. The same reasoning
rules out C and C++.

---

## Update (2026-05-29): venv policy

Python deps go into a venv, never the system interpreter (overlaying system Python broke Moonraker
in practice). The policy is shared-by-default with per-plugin opt-in: Bespok3d provides one shared
venv (`$BESPOK3D/venv`) for scripts that run from the bespok3d tree, including the daemon (now
plugin #0, ADR-0030); a plugin may declare its own venv in its plugin dir when it needs isolation
from the shared set. Klipper extras continue to live in Klipper's own space for now; revisable with
evidence.
