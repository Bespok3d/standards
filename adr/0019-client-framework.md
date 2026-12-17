# ADR-0019 - Client framework: Electron + React

**Status:** Accepted

---

## Context

The Bespok3d client app needs a UI shell that can:

- Run on macOS, Windows, and Linux
- Talk to the printer daemon over HTTPS
- Perform GPG operations (key generation, signing, verification)
- Discover printers via mDNS
- Eventually target mobile (iOS/Android)

Two candidates: **Electron** (Node.js + Chromium) and **Tauri** (Rust + system WebView).

---

## Decision

**UI: React.** The frontend is built in React regardless of shell. Svelte would be the
preference on pure technical merit - but React is the right call for the project: it is
the largest frontend ecosystem, what the most contributors already know, and lowering the
contribution bar matters here as much as it does in the daemon (ADR-0020). React works
on both Electron and Tauri - the frontend is not coupled to the shell.

**Shell: Electron** for the desktop client. Node.js + Chromium, mature ecosystem,
fastest path to a working app. The mDNS, GPG, and daemon communication libraries are
more complete in the Node ecosystem than in Rust for this use case.

**Mobile: deferred, with a planned path.** The first mobile version is not a port of
the full desktop app - it is a targeted subset: printer discovery, basic status, and
simple plugin install. Enrollment and complex operations stay on desktop for MVP.
When mobile scope is defined, the path is Tauri (mobile-capable shell), same React UI.
The business logic layer that runs in Electron's main process today becomes a shared
module - same code, different shell. This is why the architecture constraint below is
mandatory, not optional.

**Daemon API is public.** The on-printer daemon exposes a documented HTTP API
(OpenAPI/Swagger spec shipped with the daemon). Independent developers can build native
clients for any platform - iOS, Android, CLI, web - without going through the Bespok3d
app. The official client is a reference implementation, not a gatekeeper.

**Architecture constraint:** business logic - daemon communication, GPG operations,
mDNS discovery, package management state - lives in a layer that does not import
Electron-specific APIs. Electron is a shell, not a framework. This constraint is what
makes the future Tauri migration cheap.

---

## Consequences

- Desktop app ships on Electron for macOS, Windows, and Linux; mobile deferred
- The React UI can be developed and tested independently of the shell
- When Tauri mobile becomes the target, only the shell glue changes - no UI work,
  no business logic work
- The Electron binary is larger than a Tauri binary; this is acceptable for a desktop
  app where disk space is not the bottleneck

---

## Rejected alternatives

**Tauri now.** The Rust ecosystem for mDNS, GPG, and HTTPS client work is less mature
than Node's. Building on Tauri today means spending engineering time on glue that
Electron handles out of the box. Tauri's main advantages (smaller binary, native WebView,
mobile support) matter more when mobile is on the table - Tauri is the planned next shell,
not a rejected one.

**Flutter / native per-platform.** Separate macOS, Windows, and Linux codebases, or a
framework with thinner ecosystem support for GPG, mDNS, and daemon HTTP communication.
React is the better fit.
