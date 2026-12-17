# ADR-0026: Manifest declares intent, not mechanism

**Status:** Accepted  
**Date:** 2026-05-29

## Context

ADR-0004 (stow-like layout) and ADR-0010 (`.b3` format) have the manifest name concrete
destination paths via adapter variables (`$KLIPPER_EXTRAS/foo.py`) and concrete mechanisms
(`install.symlinks`, `install.patches`). Two problems follow:

- The manifest is coupled to a path layout and to a specific realization mechanism (symlink).
  A printer whose rootfs is read-only, or whose integration works better by copy than by
  symlink, cannot honor the same manifest.
- Naming paths and mechanisms in the manifest widens what a package can express. ADR-0010's
  security stance is "the daemon's capability surface is the attack surface." A manifest that
  can point a symlink at an arbitrary path is more powerful than it needs to be.

We want the manifest to declare WHAT a file is in domain terms (this is a Klipper extra, this
is a web asset) and leave HOW it lands (link vs copy, which real path) to the printer adapter.

## Decision

Three layers, with a hard boundary between them:

- **Manifest = WHAT (intent, mechanism-free).** It declares logical destinations, provided and
  required services, instrumentation intent, and managed services. It never names a real
  filesystem path and never names a mechanism.
- **Action vocabulary = the contract.** A CLOSED, core-owned, versioned set of action verbs the
  manifest may use. Verbs are gated by adapter-advertised **capability flags** (honest feature
  negotiation: e.g. file-instrumentation requires the adapter to advertise `overlay`). A verb the
  adapter does not advertise is refused with a plain "not supported on this printer", never
  silently mishandled.
- **Adapter = HOW (mechanism, per-printer).** It maps each logical destination class to a real
  path and a realization mechanism, and implements each action verb. Our U1 adapter realizes a
  placement as a symlink under the overlay; another adapter may copy. The `.b3` neither knows nor
  cares. (See ADR-0029 for the adapter contract.)

**Logical destination classes.** A payload file declares a class (draft set:
`klipper-config`, `moonraker-config`, `klipper-extra`, `moonraker-component`, `web-asset`,
`web-server`, `web-location`, `bin`, `udev-rule`, `managed-service`). The adapter owns the
class -> (path, mechanism) mapping. The packaging GUI's "where does this file go?" choice IS this
list.

**Deliberately not frozen here.** The exhaustive destination-class list and the precise per-verb
input shapes are enumerated EMPIRICALLY as the existing plugins are repacked through the GUI
packager, letting real needs surface. The *rule* (intent not mechanism; closed vocabulary;
capability-gated) is the decision; the vocabulary fills in under that rule.

**Zero plugin scripts (carries forward ADR-0010).** A long-running process is a `managed-service`
declaration (command, args, autostart, ports, venv), not a shipped init script. The adapter
generates and wires the init script. A declarative service definition is allowed; an imperative
install/config script is not.

## Consequences

- The manifest is strictly LESS powerful than before: it cannot name a path or choose a
  mechanism. The adapter stays the sole executor and the daemon verb set is the entire attack
  surface. This tightens ADR-0010 rather than loosening it.
- A package becomes portable across adapters that realize the same classes by different
  mechanisms (link vs copy).
- The daemon's package executor must dispatch declared verbs to the adapter instead of hardcoding
  symlink/patch/restart (implementation; tracked).
- Growing the vocabulary requires a core release, not a package escape hatch. Intentional, same
  posture as ADR-0010.
- Existing plugins use path/mechanism manifests and must be restructured. Acceptable and expected.
- Extends ADR-0004 (the canonical-source-in-plugin-dir principle stands; the manifest stops
  naming destinations and mechanisms) and revises the `install.*` schema of ADR-0010.
