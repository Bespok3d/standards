# ADR-0033: Progressive disclosure UX in three layers

**Status:** Accepted  
**Date:** 2026-05-29

## Context

Bespok3d serves two audiences on the same product: a non-technical user ("my granma") and a power
user ("me"). A single flat UI either overwhelms the former or constrains the latter. The
trust, signing, conflict-resolution, and instrumentation machinery is especially at risk of reading
as draconian if every detail is always in the user's face. The design intent is the opposite of
draconian: maximum transparency, the user always in control, never gatekeeping.

## Decision

**Progressive disclosure in three layers.** The UI reveals depth in supersets, not separate modes;
a user goes deeper without losing context, and defaults always target the simplest layer.

1. **dumb (granma).** It just works. Minimal choices, safe defaults, conflicts auto-resolved or
   reduced to a single A/B question. Trust shown as a plain color, no jargon. Install is "tap and
   it happens."
2. **tinkerer.** More surface: choose providers, ports, and variables; see the conflict-resolution
   screen; override defaults; pick which UI is primary.
3. **nerd.** Full control and raw access: fingerprints, hashes, diffs, the snap-diff UI, manifest
   internals, signed-list management, and the "why" behind every trust signal.

**Trust UX follows the project philosophy (ADR-0009).** Communicate confidence, never gatekeep; the
user can always override under at least a yellow banner; the explanations that make the system read
as transparent rather than draconian live at the nerd layer, available on demand.

**Attribution is a first-class surface.** We stand on the shoulders of giants and say so, with the
reason each is used: Mandrake Linux ("Holy Penguin Pee", the signed-package blessing, ADR-0032),
the apt/rpm web-of-trust model, Klipper and Moonraker, Fluidd and Mainsail, OpenSpool and Spoolman,
GNU Stow (the canonical-source-plus-symlinks layout, ADR-0004), and the overlayfs technique. The
Holy Penguin Pee easter egg lives as the verified-badge hover, a nerd-layer delight.

## Consequences

- The UI design work (including any design agent) has a concrete target: three disclosure layers,
  granma-first defaults, nerd-deep escape hatches.
- Every feature must answer "what does this look like at each layer?" A feature with no granma
  story is a design red flag.
- The trust model's complexity is hidden by default and revealed on demand, which defuses the
  draconian reading while keeping full transparency for those who want it.
- Credits are part of the product, not an afterthought, reinforcing the standing-on-giants stance.
