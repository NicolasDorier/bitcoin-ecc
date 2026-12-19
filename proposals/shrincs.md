# SHRINCS (BIP 363): compact hash-based signatures

- **Sources:** [BIP 363 draft][spec] · [bitcoin/bips PR #2407][pr].
- **Reviewed:** 2026-12-19; BIP 363 v0.2.0 overview, sizes, and signing-state
  requirements at `19e39029f73ff8a1b096ec67798d8d9675955406` (PR #2407);
  BIPs 141 and 342 at `0920e60638546bbb982dd5f2b7ad21a9f4617ea6`.
- **Status:** Draft, assigned 2026-12-15. The [security proof][proof] is in progress.

## Overview

SHRINCS (“Shrunken SPHINCS”) uses SHA-256 for post-quantum signatures.
By default, the same public key accepts either a smaller **stateful** signature
or a larger **stateless** one. A wallet can use stateless signing from the
start or switch to it after restoring a seed backup.

| Property | Stateful mode | Stateless mode |
| --- | --- | --- |
| Signature size (raw bytes) | 548–4,615 | 5,777 |
| Signature witness contribution (vB) | 137–1,153.75 | 1,444.25 |
| Persistent signing history | Required to prevent one-time-key reuse | Not required |

The vB figures assume the signature is witness data under [BIP 141][segwit].
They exclude serialization overhead and the public key (48 raw bytes; 12 vB
in the witness). Only the whole transaction's virtual size is rounded up.

## Stateful hash-based signing

The signer chooses how to arrange one-time keys in a tree. An unbalanced tree
keeps the first few signatures small but makes later ones larger. A balanced
tree gives constant-size signatures.

Reusing a one-time key for a different message can enable forgery. Signers
must [durably record the next counter or its exhaustion][state] **before
computing** a stateful signature. They must prevent concurrent signing and
never restore a counter from backup.

A seed backup cannot recover signing history. Neither can a blockchain scan:
some signed transactions may never have been broadcast.

## Stateless hash-based signing

Stateless signing uses SLH-DSA algorithms with **non-standard parameters**
and a budget of 2^40 signatures per public key. SHRINCS is not a NIST standard.

If the counter is lost, uncertain, or exhausted, the signer must stop stateful
signing. Switching to stateless signing cannot undo earlier one-time-key reuse.

## Role in Bitcoin migration

BIP 363 specifies key generation, signing, and verification. Bitcoin would need
a separate consensus change to verify SHRINCS signatures. Even the smallest
signature exceeds [BIP 342's limit][tapscript] of 520 raw bytes per Tapscript
stack element.

The [cryptography-upgrade proposal](cryptography-upgrade.md) would use SHRINCS
as a backup to P-521 spending. [Hashcover](hashcover.md) would let wallets
choose whether to use SHRINCS, without mandatory [Tripwire](tripwire.md).

[gmaxwell expects](../notes/gmaxwell-p521-migration.md) early use to be mostly
stateless until suitable HSM or hardware-wallet support exists, increasing
competition for migration blockspace.

[STARK aggregation](stark-aggregation.md) could save blockspace by replacing
many signatures with one proof.

[spec]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md
[pr]: https://github.com/bitcoin/bips/pull/2407
[proof]: https://github.com/SHRINCS/Security-Analysis
[state]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md#on-managing-state
[segwit]: https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
[tapscript]: https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki#resource-limits
