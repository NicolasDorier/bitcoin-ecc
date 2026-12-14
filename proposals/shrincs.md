# SHRINCS: compact hash-based signatures

- **Source:** [SHRINCS draft specification][spec].
- **Reviewed:** 2026-12-13 at commit `f6ec72bce4835a4b881a759c464c34c1aeb6d7a8`;
  overview, rationale, and state-management requirements.
- **Status:** Draft scheme. The security proof is still in progress.

## Overview

SHRINCS (“Shrunken SPHINCS”) uses SHA-256 for post-quantum signatures.
The same public key accepts either a smaller **stateful** signature or a
larger **stateless** one. This lets a signer switch modes if it loses its
signing history.

| Property | Stateful mode | Stateless mode |
| --- | --- | --- |
| Signature size (raw bytes) | 548–4,619 | 5,777 |
| Signature witness contribution (vB) | 137–1,154.75 | 1,444.25 |
| Persistent signing history | Required to prevent one-time-key reuse | Not required |

These figures cover only the signature. They exclude serialization overhead
and the public key (48 raw bytes; 12 vB in the witness).

## Stateful hash-based signing

Reusing a one-time key for a different message can enable forgery. Signers
must [save state before releasing a signature][state] and never restore old
counters. Cloned devices and concurrent signing can also cause reuse.

A seed backup cannot recover signing history. Neither can a blockchain scan:
some signed transactions may never have confirmed.

## Stateless hash-based signing

Stateless signing uses SLH-DSA algorithms with **non-standard parameters**
and a budget of 2^40 signatures per public key. SHRINCS is not a NIST standard.

If state is lost, uncertain, or exhausted, the signer must stop stateful
signing. The stateless fallback cannot undo earlier one-time-key reuse.

## Role in Bitcoin migration

The [cryptography-upgrade proposal](cryptography-upgrade.md) uses SHRINCS as the
post-quantum backup to compact P-521 spending. SHRINCS does not require a
particular [Tripwire](tripwire.md) policy.

[gmaxwell expects](../notes/gmaxwell-p521-migration.md) early use to be mostly
stateless until suitable HSM or hardware-wallet support exists, increasing
competition for migration blockspace.

[STARK aggregation](stark-aggregation.md) could save blockspace by replacing
many signatures with one proof.

[spec]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md
[state]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md#on-managing-state
