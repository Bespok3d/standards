# ADR-0014: Manifest-embedded conflict resolutions

**Status:** Accepted (designed; no runtime reader, see the note)  
**Date:** 2026-05-21

> **Note, 2026-08-30.** This ADR describes a design that was never built. Three corrections.
>
> **The key has no reader.** `conflict_resolutions` is declared empty by every published plugin, and
> neither the app nor the daemon evaluates it. Nothing here is behaviour a reader can rely on.
>
> **The firmware case is a matrix, not a resolution.** A package that must differ per firmware
> release carries one fragment per release shape in the `variants` array on its own `instrument`
> entry, matched on `when.fw_min` against the facts the jinni reports, first match wins. For the U1
> base layer that is one diff per stock file per release shape, and a printer running a release no
> fragment fits is refused rather than handed the wrong one.
>
> **The cross-plugin case is obsolete.** Two plugins can no longer contend over a stock source file,
> because ADR-0043 gives each such file exactly one owning base plugin and no feature plugin patches
> at all. There is nothing left for a resolution entry to arbitrate.
>
> **A patch that stops applying is fixed in the open, not on the printer.** When a firmware release
> moves a file out from under a fragment, the fix is a new fragment in the base plugin that owns that
> file. A user who works one out uses the dev tools and lands it as a PR on that base plugin's repo
> under `plugins/`. There is no in-app resolution contribution path and no signed-resolution flow.

## Context

Plugins interact with the same printer - the same config files, the same services, the
same hardware. Conflicts are inevitable: two plugins both wanting to own the camera
service, a patch that works on FW 1.2.x but breaks on 1.3.x, a dependency that ships
a different version of a shared library.

The naive approach is to surface a conflict resolution UI and ask the user to figure it
out. This is the right answer for power users and wrong for everyone else. The goal is
to resolve conflicts automatically when the answer is known, and to have a path for
known conflicts to become known solutions quickly.

## Decision

A package manifest can include a `conflict_resolutions` array. Each entry describes a
known conflict, the conditions under which it occurs, and a signed resolution to apply:

```json
"conflict_resolutions": [
  {
    "id": "camera-lmd-fw-1.3.0",
    "description": "lmd patch path changed in FW 1.3.0; use alternate patch",
    "condition": {
      "adapter": "snapmaker-u1",
      "fw_min": "1.3.0",
      "fw_max": "1.3.x",
      "conflicts_with": "adapter:lmd-patch"
    },
    "resolution": "files/conflict-patches/lmd-1.3.0.patch",
    "signed_by": "FINGERPRINT",
    "url": "https://github.com/example/plugin/wiki/lmd-1.3.0-conflict"
  }
]
```

**Conditions** can match on adapter, firmware version range, and what the conflict is
with (another package's `provides` claim, or an adapter-specific constraint). When a
conflict is detected during install, Bespok3d evaluates conditions in order and applies
the first matching resolution.

**Resolution trust follows signing key trust:**

- Signed by the same key as the package → applied automatically, no user prompt
- Signed by a Bespok3d org key → applied automatically
- Signed by a Manufacturer key → applied automatically if the printer's adapter was
  published by that manufacturer; otherwise treated as community tier
- Signed by a community key (GitHub-verified) → applied with attribution shown:
  "Applying community fix contributed by @username - confirm?"
- Signed by an unknown key → presented but not auto-applied; user must explicitly
  accept

**The conflict UI is graduated:**

1. Condition matches + trusted signer → silent auto-resolution, noted in install log
2. No auto-resolution, simple exclusive conflict (two plugins claim same `provides`) →
   "Plugin X is already installed and provides the same service. Replace it with Y?"
3. No auto-resolution, complex conflict → resolution screen, with "skip for now" as
   the prominent option
4. User needs help → "Report this conflict" opens an issue on the *package's* GitHub
   repo (the manifest's `source` URL); no Bespok3d support channel is involved

**Contribution path.** A user who hits an unresolved conflict and finds a solution can
submit it as a pull request to the package repo. The maintainer adds it to the
`conflict_resolutions` array, signs it, and ships it in the next package version.
The solution is now available to everyone who installs or updates that package.
Solutions contributed by community members can be signed by their own key (community
tier) rather than requiring the maintainer to sign them - the trust tier of the
resolution reflects who validated it.

## Consequences

- Known conflicts are resolved without user involvement; the experience degrades
  gracefully as conflicts become less well-understood
- Resolution knowledge accumulates in the package itself and propagates to all users on
  update - no central conflict database needed
- The contribution path is lightweight (a PR to a package repo) and does not require
  Bespok3d project involvement
- Conditions must be expressible in the manifest format; conflicts that require
  arbitrary logic to detect cannot be auto-resolved
- The graduated UI requires the client to implement all three levels; skipping any
  level degrades the experience at that tier
- Firmware version ranges in conditions depend on the adapter correctly reporting its
  firmware version via `capabilities()` - adapters that do not report version cannot
  trigger version-gated resolutions
- The optional `url` field in a resolution entry links to external documentation (a
  blog post, wiki page, or issue thread) for users who want to understand why a
  resolution exists before accepting it
