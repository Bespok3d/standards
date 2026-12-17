# ADR-0012: Federated registry - lists of lists, no central server

**Status:** Accepted  
**Date:** 2026-05-21

## Context

A plugin catalog needs to be discoverable. The design constraint is that Bespok3d
should not require a central server - not for hosting, not for coordination, not for
anything. The options were:

- **Central registry server**: Bespok3d hosts a canonical package list. All installs
  go through it. Full visibility, easy moderation - but it's a server to maintain, a
  gatekeeping mechanism, and a single point of failure. Conflicts with the project's
  goals.

- **Bundled-only list**: the project ships a curated list that only the project can
  update. Safe, simple, but closed. Defeats the community-driven publishing model.

- **Federated signed indexes**: anyone can publish a signed `index.json` hosted
  anywhere. Bespok3d ships with a bundled official list. Users add third-party lists.
  Lists can reference other lists. No central authority; trust is in the list
  maintainer's GPG key.

## Decision

A **registry** is a signed `index.json` file hosted anywhere (GitHub Pages, any static
host, a local file). Its signature is a detached GPG sig from the list maintainer.
Bespok3d verifies the signature before consuming any list contents.

A **curated list** is just a registry. A **list of lists** is a registry whose entries
point to other registries rather than (or in addition to) individual packages. This
composes arbitrarily - a community member can publish a "best camera plugins" list that
Bespok3d users subscribe to without any involvement from the project.

Bespok3d ships with one bundled registry: the official project list. This is the
default. It is not privileged in the protocol - it is just another signed index, and
users can remove it.

Third-party registries are added by the user explicitly (Settings → Registries →
Add). The client fetches, verifies the signature, and merges the plugin catalog.
Trust in a list's contents flows from the list maintainer's GPG identity tier (see
ADR-0009, ADR-0013): a list signed by an unknown key shows an "unknown source" warning;
a list signed by a GitHub-verified identity shows "community list by @username".

**External ranking indexes** are a special case of a list: a signed `index.json` with
a `score` field on each entry. Any list maintainer can publish rankings. Bespok3d
surfaces the score if the user has subscribed to that index. There is no canonical
ranking; different lists can rank the same plugin differently. Users can weight or
ignore any ranking source.

## Consequences

- Anyone can publish a plugin list with no permission or coordination with the project
- The project cannot be the sole gatekeeper of discoverability
- Trust in a list is trust in its GPG-verified publisher - the same model as packages
- Bespok3d must handle list conflicts gracefully (same plugin in multiple lists,
  different versions or metadata) - latest version from the highest-trust source wins,
  with user override
- There is no canonical download count or ranking - aggregation across lists is
  local and user-controlled
- The official project list can be maintained as a static file in a GitHub repo,
  updated via PRs - no server, no deploy pipeline beyond a static file commit
