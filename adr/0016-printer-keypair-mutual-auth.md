# ADR-0016: Printer keypair and mutual authentication

**Status:** Accepted  
**Date:** 2026-05-21

## Context

The daemon needs to authenticate two things on every connection:

- That the client is authorized to talk to this printer
- That the printer is the printer the client thinks it is

The user's GPG key (ADR-0009) handles the first half: the daemon stores the user's
public key in its ACL and verifies incoming connections against it. But without the
printer having its own keypair, the second half is unaddressed. A rogue device on the
same network could impersonate a printer - the client has no basis to reject it.

The SSH model solves exactly this: client key authenticates the client, host key
authenticates the server. Both sides verify each other. The result is mutual
authentication with no trusted third party.

## Decision

Every Bespok3d daemon generates a GPG keypair on first start. This is the printer's
identity. The keypair is stored in `$BESPOK3D/etc/daemon/` - persistent storage that
survives OTA firmware updates. The private key never leaves the printer.

**At install time** (over SSH, before the daemon is running):

1. The install script starts the daemon for the first time
2. The daemon generates its keypair and stores the private key locally on the printer
3. The install script retrieves the daemon's public key and stores it in the client's
   known-printers list (alongside the printer's mDNS name and adapter type)
4. The install script gives the client's public key to the daemon → the daemon writes
   it to its ACL as the first authorized key

The path is now sealed. The install script's SSH access is the bootstrap; after this
point, the daemon is the only gate.

**On every subsequent connection:**

- Client proves identity: signs a challenge with the user's private key; daemon verifies
  against its ACL
- Daemon proves identity: signs a challenge with the printer's private key; client
  verifies against its known-printers entry

If either side fails verification, the connection is rejected. No fallback, no prompt.

**ACL management:** Adding a new authorized key requires a connection from an existing
authorized key. The first key in (the install client) is implicitly the initial
administrator. Future keys (a second device, a collaborator) must be authorized by a
key already in the ACL. There is no other path in.

The printer's public key is its stable identity across reboots, OTA updates, and IP
changes. mDNS gives you the current address; the key fingerprint tells you it's the
same printer you enrolled.

**Key rotation.** If the printer's key is compromised or needs to be rotated:

1. An authorized client sends a rotate command to the daemon
2. The daemon generates a new keypair in `$BESPOK3D/etc/daemon/`
3. The daemon creates a GPG transition statement: signed by **both** the old and new
   keys, containing both fingerprints
4. The transition statement is sent to the requesting client (and available to other
   enrolled clients on next connection)
5. The client verifies the transition statement with the old key it already trusts,
   then updates its known-printers entry with the new fingerprint
6. The old key is invalidated; new connections must use the new key

For publisher key rotation (user's signing key):

1. User generates a new GPG keypair locally
2. Creates a transition statement signed by both old and new keys
3. Publishes the new key and transition statement to their `bespok3d-publisher` repo
   (`{old_fingerprint}-transition.asc`)
4. When the client encounters a new fingerprint from a known GitHub publisher, it checks
   for a transition statement signed by the key it previously trusted; if valid, it
   auto-upgrades trust to the new key and shows a notification
5. Old packages remain verifiable with the old key; new packages use the new key

Rotation must be designed in from the start - adding it later breaks the protocol for
clients that have already enrolled.

## MITM safety

The mutual authentication model is structurally resistant to man-in-the-middle attacks.

**After enrollment:** The TLS certificate is pinned at enrollment (TOFU). An attacker
cannot present a different certificate without the client rejecting the connection. Every
request is also GPG-signed at the application layer. If an attacker somehow broke TLS,
they still cannot forge valid GPG signatures without the private keys. Both layers must
be compromised simultaneously - not a realistic attack on a local network.

**At enrollment (the one open window):** TOFU happens once. An attacker on the same
network could attempt to respond to the mDNS query before the printer does. However:
the enrollment handshake requires the printer to sign a GPG challenge with its private
key. An attacker without that key cannot complete the handshake - they would enroll
their own key fingerprint instead, which the user could detect by comparing fingerprints.

Mitigation: the client app displays the printer's GPG fingerprint at the end of
enrollment, and the printer should display it too (on screen, or in the manufacturer's
documentation). Fingerprint comparison defeats the MITM. The threat model is identical
to SSH's first-connection prompt.

**Physical access:** If an attacker has physical access to the printer, they can read
the private key from `$BESPOK3D/etc/daemon/`. This is a hardware/OS concern, not a
Bespok3d concern. Full-disk encryption on the printer's storage is the mitigation.

**Summary:** The architecture provides the same MITM resistance as SSH, under the same
assumptions. The enrollment window requires the same user discipline (verify the
fingerprint). After enrollment, the dual-layer protection makes the connection
effectively proof against network-level attackers.

## Consequences

- Mutual auth means neither side can be impersonated - not the client by a rogue device,
  not the printer by a rogue host
- The printer's key fingerprint is the stable identifier for fleet management - more
  reliable than hostname or IP
- First-install bootstrap still uses SSH (the default password); this is the one moment
  where the path is not yet sealed, and it is acceptable because SSH access requires
  being on the same network as the printer
- Key generation at first daemon start means the private key is generated on the printer
  itself and never transmitted - the private key never leaves the device that owns it
- Multi-device authorization (phone + laptop, or multiple team members) is supported by
  the ACL model: each device holds its own keypair, each is authorized by an existing
  ACL member; this is future scope but falls out of the architecture naturally
- If a device is lost or compromised, its key is removed from the printer's ACL by any
  other authorized key holder - revocation requires no central authority
