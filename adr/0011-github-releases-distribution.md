# ADR-0011: GitHub releases as the distribution channel

**Status:** Accepted  
**Date:** 2026-05-21

## Context

`.b3` packages need somewhere to live. The options were:

- **Bespok3d-hosted package server**: full control, but requires infrastructure,
  maintenance, uptime obligations, and ongoing cost. Directly contradicts the goal of
  not maintaining a server. Also a single point of failure and a gatekeeping mechanism.

- **Self-hosted by publisher (any URL)**: maximum flexibility, zero infrastructure
  requirements for the project. But no CDN, no versioning convention, no download
  statistics, and a reliability burden on every publisher.

- **GitHub releases**: publishers use their existing GitHub repos. GitHub provides CDN,
  versioning (tagged releases), asset hosting, and a public download count API - all
  for free, with no Bespok3d server in the path.

## Decision

Packages are distributed as GitHub release assets. A publisher tags a release in their
package repo; the `.b3` file and `manifest.json.sig` are uploaded as release assets.
The registry index (`index.json`) links to the release asset URL.

GitHub releases is a **required baseline**, not the only option. The format is
distribution-agnostic - any HTTPS URL pointing to a `.b3` file works. But a package
that is not distributed via GitHub releases cannot appear in any curated registry list
(it has no stable, versioned, publicly auditable release history to link to).

**Download counting** falls out of this choice without additional infrastructure.
GitHub's public API (`GET /repos/{owner}/{repo}/releases`) returns a `download_count`
per asset. Bespok3d reads this when rendering the plugin catalog. No Bespok3d server
tracks installs; the count reflects GitHub downloads, which is a reasonable proxy.

## Consequences

- No Bespok3d server required for package hosting or distribution
- CDN and asset delivery handled by GitHub
- Download counts are available immediately, without any additional instrumentation
- Publishers need a GitHub account and a public repo - a low bar, already required for
  key enrollment (see ADR-0013)
- Download count reflects GitHub asset downloads, not confirmed installs - it is a
  directional signal, not an exact measurement
- If GitHub is unavailable, package installation from the registry is unavailable;
  this is acceptable given that the alternative (running a server) has worse failure
  modes and higher ongoing cost
- This is a pragmatic starting point; nothing in the `.b3` format or the registry
  protocol requires GitHub - the coupling is in the registry convention, not the format
