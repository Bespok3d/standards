# ADR-0018: Daemon wire protocol - HTTPS transport with GPG application auth

**Status:** Accepted  
**Date:** 2026-05-21

## Context

The Bespok3d daemon needs a wire protocol that provides:

- **Transport encryption**: data in flight cannot be read by a third party on the
  same network
- **Client authentication**: the daemon only responds to authorized clients
- **Daemon authentication**: clients know they are talking to the right printer, not a
  rogue device
- **Replay prevention**: a captured request cannot be replayed later

GPG keypairs already exist on both sides for identity (ADR-0016). The question is
whether GPG can also serve as the transport layer, or whether a separate mechanism is
needed.

GPG is not designed for streaming encryption. Using it to encrypt a bidirectional
request/response channel would require encrypting/decrypting every message in full,
adding significant latency and CPU cost, and effectively reinventing TLS - but without
TLS's decades of optimization, implementation maturity, and hardware acceleration.

TLS, on the other hand, is exactly designed for this: efficient streaming encryption,
hardware-accelerated on modern chips, battle-tested implementations in every language.
The problem with TLS in this context is the certificate authority model: we have no
CA, and we do not want one. Self-signed certificates are the answer, with the same
TOFU (trust on first use) pinning model that SSH uses.

## Decision

**Transport: HTTPS (HTTP/2 over TLS)**  
The daemon generates a self-signed TLS certificate on first start. The certificate's
fingerprint is pinned by the client at enrollment (stored in the known-printers entry
alongside the GPG fingerprint). After that, the client verifies the cert fingerprint on
every connection - exactly as SSH verifies the host key. No CA, no certificate chain,
no external trust anchor.

**Application auth: GPG-signed requests**  
Every API request includes a GPG signature from the client, covering:

- The request method and path
- The request body (if any)
- A timestamp (ISO 8601, UTC)

The daemon verifies the signature against its ACL before processing any request. The
timestamp must be within a configurable window (default: ±30 seconds) to prevent replay.
The daemon's responses are GPG-signed by the daemon's own key; the client verifies.

**Enrollment captures both pins:**

```json
{
  "name": "My U1",
  "adapter": "snapmaker-u1",
  "gpg_fingerprint": "PRINTER_GPG_FINGERPRINT",
  "tls_cert_fingerprint": "SHA256:...",
  "address": "my-printer.local"
}
```

**Summary of what each layer provides:**

| Concern | Mechanism |
| --- | --- |
| Transport encryption (eavesdropping) | TLS (self-signed, pinned) |
| Client identity | GPG signature on every request |
| Daemon identity | TLS cert pinning + GPG signature on responses |
| Replay prevention | Timestamp in signed request body |
| MITM prevention | Both cert and GPG fingerprint pinned at enrollment |

**Key algorithm: Ed25519 is mandatory for daemon-generated keys.** The daemon generates
its keypair at first start - we control the algorithm. RSA-4096 signing takes ~80ms on
a slow ARM chip; Ed25519 takes ~0.1ms. On a printer that is already doing motion
planning, 80ms crypto spikes per API call are unacceptable. Ed25519 eliminates the
concern entirely.

User-facing keygen (`bespok3d keygen`) defaults to Ed25519 and the UI explains why.
Users can choose RSA if they have a specific reason, but they are warned about the
performance implication on the printer.

**Installs never happen during a print.** The daemon checks Moonraker state before any
package operation and blocks installs, updates, and uninstalls while the printer is
printing. The crypto overhead of routine API calls (status, capabilities) with Ed25519
is sub-millisecond and irrelevant to print job stability.

## Consequences

- No external CA or PKI dependency - the printer and client each carry their own
  self-signed cert and GPG key; trust flows from enrollment, not from a third party
- The TOFU model is consistent with SSH and familiar to technical users; the UX for
  non-technical users is "scan this QR code / click confirm during setup" - same as
  pairing a device
- Cert rotation (e.g. cert expiry) needs handling: the daemon generates a new cert and
  sends a signed notification to enrolled clients; clients verify the notification with
  the GPG key they already trust, then update the cert pin
- Clock skew matters: the ±30 second replay window requires roughly synchronized clocks;
  the daemon should check and warn if the client's timestamp is more than a few minutes
  off
- All of this is standard, well-understood, and has library support in every major
  language - no novel cryptography required
