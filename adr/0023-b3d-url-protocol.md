# ADR-0023 - `b3d://` URL protocol

**Status:** Accepted (revised 2026-05-28: path-based entity shape supersedes the v1 action-based shape)

---

## Context

As the ecosystem grows, there are scenarios where an external source - a registry
website, a forum post, a manufacturer's documentation, **another plugin's description
field** - should be able to link directly into a Bespok3d action: install this plugin,
add this registry, view this printer. Without a custom URL scheme, the user has to copy-paste
identifiers into the app manually.

Additionally, deep-link capabilities are useful for the OAuth Device Flow callback
(ADR-0015) and for future inter-app coordination.

---

## Decision

Bespok3d registers the `b3d://` custom URL scheme on install. The app handles `b3d://`
URLs on macOS, Windows, and Linux.

### URL shape - entity paths (primary model)

A `b3d://` URL is a path that traverses system entities. The system decides what to do
based on what the path resolves to.

```
b3d://<publisher>/<entity-name>
```

Where:

- `<publisher>` identifies the publisher of the entity. **For now this is a free-form
  string** (e.g. `bespok3d-org`). This is a deliberately weak v1 implementation and
  will be revised toward cryptographic identity (per the GPG flat-peer architecture,
  ADR-0008/0009). It works in a pinch.
- `<entity-name>` identifies a plugin or a bundle by its `name` field. The system
  looks up the entity, infers the type, and routes:
  - Plugin → open the plugin detail panel in the store, prefilled for install
  - Bundle → open the bundle detail panel, prefilled for install with all constituents listed

Examples:

| URL | Effect |
| --- | --- |
| `b3d://bespok3d-org/webcam-builtin` | Open the `webcam-builtin` plugin in the store |
| `b3d://bespok3d-org/cameras-all` | Open the `cameras-all` bundle (when bundles ship) |
| `b3d://acme/my-thermal-sensor-pack` | Open a third-party plugin by publisher `acme` |

This is the **primary model** for entity references. Cross-plugin links inside
descriptions, forum posts, manufacturer documentation - all use this form.

### Reserved-prefix actions (special, non-entity operations)

Some operations are not "open this entity" - they're system actions that don't map to
an entity name. These keep the v1 action-verb shape and live in a reserved namespace
(no real publisher will ever use these top-level names):

| URL | Effect |
| --- | --- |
| `b3d://registry/add?url=<encoded-url>` | Prompts the user to add a registry |
| `b3d://printer/<fingerprint>` | Opens the printer detail screen for a known printer |
| `b3d://auth/callback?...` | OAuth Device Flow callback (ADR-0015) |

The reserved prefixes (`registry`, `printer`, `auth`) are not valid publisher names -
the URL parser routes them through the action handlers instead of the entity resolver.

### Handling rules

- If the app is not running, the OS launches it and it handles the URL on startup.
- Every `b3d://` URL that triggers a state change (install, registry add) requires
  explicit user confirmation - a URL is never a silent command.
- Unknown entities are surfaced as "not found" with the publisher and name shown, not
  silent failures. Unknown actions in the reserved namespace are logged and ignored.
- The renderer treats `b3d://...` strings inside plugin/bundle description fields as
  clickable references and routes them through the internal entity resolver without
  going through the OS protocol layer.

### The protocol name

`b3d` stands for "be freed" - consistent with the project's naming.
Short, unambiguous, unlikely to conflict with other registered schemes.

---

## Consequences

- **Cross-plugin discoverability becomes a primitive.** A plugin's description can
  point to companion plugins / required bundles by URL, the renderer makes those
  clickable, the user lands on the right card without typing anything.
- Registry websites and documentation pages can offer one-click install links.
- The scheme must be registered correctly on each platform; this is boilerplate
  Electron handles via `setAsDefaultProtocolClient`.
- Any website can construct a `b3d://` URL - intentional and not a security concern
  because every state-changing action requires user confirmation before executing.
- **Publisher-as-free-string is a known weakness.** Two different real publishers
  could pick the same `publisher` string and collide; nothing today prevents this.
  The revision toward cryptographic publisher identity (key fingerprint or signed
  publisher record) is the planned fix. Tracked under the broader flat-peer security
  work, not blocking v1.
- The reserved-prefix action namespace is small and unlikely to grow much. If it does,
  introducing `b3d://_/` as a sentinel prefix for system actions stays an option.

---

## Update (2026-05-29): canonical identity is `user@githost/item`

The "publisher-as-free-string is a known weakness" noted above is resolved by adopting
`user@githost/item` as the canonical package identity, so a `b3d://` entity URL is
`b3d://user@githost/item`. `user@githost` is also where the publisher's GPG public key is
discovered (ADR-0013), tying addressing, trust, and deep-linking to one cryptographic identity and
removing the free-string collision risk. `item` resolves to a `plugin` or a `list` (a curated
registry, ADR-0012). The entity-path routing model above is unchanged; only the publisher segment
is now identity-bearing rather than free-form.
