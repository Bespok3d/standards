# ADR-0034: Sideloaded local packages (user-managed local source)

**Status:** Accepted
**Date:** 2026-06-06

## Context

Testers need to try plugin builds that are not published yet, and plugin authors using the future
**Create** tool need somewhere for their work-in-progress `.b3` to live before it has a list. Until
now the catalog had exactly two locked sources: the bundled offline index and the official online
list (`main/registry.ts` `configuredSources()`).

The federated catalog already keeps every same-name variant of a plugin
(`registry-resolve.ts` `collapseToVariants` -> `Plugin.sources[]` -> the **Versions** tab), tracks
per-printer install provenance (`PrinterRecord.installedSources[id] = registry_url`), and resolves a
disk source's `.b3` through `resolveArchiveBytes` (`join(dirname(registry_url), download_url)`). So a
user-managed source is just **another disk source**, and the daemon installs whatever bytes it is
handed. No daemon changes.

## Decision

Add a third, user-managed source: a `.b3` dropped on the app (or opened via the `.b3` OS file
association) is validated, copied into `userData/local-plugins/`, indexed with the same pure
`buildIndex` the bundled index uses, and surfaced as an installable variant.

**Identity, not pedantry.** Every registry cares about exactly two things: *can this package actually
be installed*, and *is its identity well defined and traceable*. Validation enforces only that:
`manifest.json` parses, `name` matches `^[a-z0-9][a-z0-9-]*$`, `version` matches `^[0-9][0-9a-zA-Z.+-]*$`,
and `install` is an object. Anything else (title, description, tagline, category) is optional; a
`metadataComplete` flag lets the UI *hint* that a published release wants the full set, without
rejecting the file. An invalid file gets a clear per-file error plus a clue (not a zip, no manifest,
no name), and is non-fatal to the rest of the batch.

**Trust + labelling.** The user-local source is disk-pathed (so `isLocalRegistry` is true), trust
`any` (an unverified user file), `locked: false`, labelled distinctly from the bundled offline copy.
It coexists with bundled/online copies of the same id; the Versions tab labels each by source and
badges the local one.

**Origin seam.** Each local package records an origin (`'sideloaded' | 'created'`) in `origins.json`.
Sideloaded (dropped) and Created (authored via the Create tool) packages take the *same* ingest path;
the origin is persisted now so the two can be distinguished in the UI later with no migration.

**One local copy per id.** Re-dropping a newer build replaces the prior local `.b3` (and its staged
docs); the local registry holds at most one version of a given id.

**Install-time version choice.** When a plugin has more than one source, the first Install click opens
the Versions picker so the user explicitly chooses which version/source before it installs. General
behaviour: it benefits bundled-vs-online too.

**Removal with the user's final say.** Removing a local package is gated by a single explained dialog
(no separate "are you sure" - the explanation *is* the gate):

- Not installed from local anywhere: delete the `.b3` + staged docs + reindex.
- Installed from local on >= 1 printer: a multi-action dialog names the affected printers and offers
  *Remove from Bespok3d + printer(s)* (uninstall each, then delete) or *Remove from Bespok3d, keep on
  printer(s)* (delete locally only). The keep option's explainer is dynamic: it offers "switch to
  another source" only when one exists.

**Orphans (the remove-only state).** After "keep on printer" with no other source, the plugin is
installed but in no catalog source. It is surfaced as a synthetic catalog entry with an empty
`sources[]` (`data/orphans.ts`), shown only while a managed printer is selected, with an Explainer
("installed, no source") and a footer that offers only Uninstall.

## Consequences

- The local source is permanent infrastructure:
  it is the same path the Create tool's authored plugins will use.
- `local-store.ts` stays a strict leaf (only `fs` + `adm-zip` + `app.getPath`); all composition with
  printers/catalog lives at the IPC layer, so the local registry cannot become a coupling hub.
- Sideloaded docs are not build-bundled, so they are staged on disk and read at runtime
  (`localStore:doc`); a package with no `doc/` shows "this package has no documentation".
- No daemon, transport, or package-format change: a sideloaded `.b3` is a normal package from a disk
  source.
