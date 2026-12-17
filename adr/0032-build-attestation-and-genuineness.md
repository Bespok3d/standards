# ADR-0032: Build attestation, copycat threat model, client-genuineness soft signal

**Status:** Accepted (pre-installed-daemon attestation open)  
**Date:** 2026-05-29

## Context

ADR-0009 (GPG signing, trust tiers) and ADR-0016 (printer keypair, mutual auth) establish
*identity*: who published a package, and that a client and a printer are who they claim once the
daemon exists. They do not answer two further questions:

- Is the daemon SOFTWARE on this printer the genuine, blessed build, or a tampered/counterfeit one?
- Can a user tell the genuine client from a copycat (the "unsavory fork masquerading as the
  original" problem, e.g. the many fake OrcaSlicer builds)?

The protocol is open: anyone may write a daemon, an adapter, or a client. The Bespok3d org's role
as quality warranter is therefore REPUTATIONAL, realized through signed lists and trust tiers, not
technical lockout (an open protocol and "only my software may speak it" are contradictory goals).
The goal is **trust, not control**: a fork CAN speak the protocol; the system makes the genuine
build verifiable and flags the rest, with user override allowed under at least a yellow banner.

## Decision

**Build attestation (app verifies daemon), before ADR-0016.** ADR-0016 governs trust once the
daemon exists; attestation is the step before that. The app hashes the daemon's REAL on-disk bytes
over SSH (an independent channel = ground truth; it never trusts a daemon's self-reported hash,
since a hostile daemon lies) and compares against an org-SIGNED list of blessed daemon builds. An
unknown hash is FLAGGED (yellow), not blocked. Because the daemon is plugin #0 and `.b3` is
GPG-signed (ADR-0010 / ADR-0030), this unifies with package signing: the org maintains a signed
registry of blessed daemon hashes / publisher keys, and alternative implementations are added once
vetted. This is robust today because the app deploys the daemon and so holds the bytes and the SSH
channel.

**Zero-trust posture (app side).** The app releases NO user information to a daemon until it has
fingerprinted it (build attestation above plus the ADR-0016 TLS-cert pin). On every reconnect it
re-checks before releasing any key or config.

**Daemon verifies operator: already solved.** ADR-0016's ACL (the GPG key authorizes the operator)
is the property that actually matters and is enforced.

**Daemon verifies app genuineness: soft signal only.** Proving the connecting software is an
unmodified official build is remote attestation / DRM; it cannot be hardened without a client-side
hardware root of trust, because any embedded credential is extractable, and it fights the open
protocol. So it is treated as a trust signal, not a barrier:

1. Supply-chain integrity is the defensible win: code-sign and notarize the official client and
   publish its hash, so users verify what they DOWNLOADED.
2. Protect the key, not the binary: keep the operator key in the OS keychain and require user
   confirmation for sensitive ops, so a rogue client cannot silently abuse a real key.
3. Optional org-signed app-attestation the daemon checks against the org app key; documented as an
   identity-confidence signal with yellow-banner override, never as a guarantee.

**The non-spoofable lever** is the org SIGNING KEY on artifacts: a copycat can fork the code but
cannot forge the org's blessing on packages, daemons, or lists. Genuine artifacts carry the
blessing; copycats cannot reproduce it. This, plus a single canonical signed distribution, is what
spares the project from writing "beware of copycats" on the repo.

## Open

Pre-installed daemons (printers shipping with the daemon, no SSH window) cannot be byte-hashed over
an independent channel. Shape of the future answer: the pre-installed daemon ships a certificate
chaining to a blessed org/vendor key, and the app verifies that chain plus challenge-response
possession instead of hashing. Deferred.

## Consequences

- app -> daemon genuineness is verifiable and built now; daemon -> operator is done (ADR-0016);
  daemon -> app genuineness is demoted from hard security to supply-chain plus a labeled soft
  signal.
- The org's warranter role is real (it owns the signed lists every client displays) without
  claiming a guarantee the architecture cannot deliver.
- Attribution: when an artifact's org signature verifies clean, the verified-badge hover reads
  "blessed with Holy Penguin Pee", crediting the Mandrake Linux lineage of signed-package
  blessing. See the attribution surface in ADR-0033.
- Extends ADR-0009 and ADR-0016.
