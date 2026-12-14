# SHRINCS: compact hash-based signatures

- **Source:** [SHRINCS draft specification][spec].
- **Reviewed:** 2026-12-13 at commit `f6ec72bce4835a4b881a759c464c34c1aeb6d7a8`;
  overview, rationale, and state-management requirements.
- **Status:** Draft signature scheme; security proof is work in progress.
  Not deployed in Bitcoin.

## Overview

SHRINCS (“Shrunken SPHINCS”) is a proposed SHA-256-based post-quantum signature
scheme. It aims to reduce signature sizes without relying on ECDLP.

One public key accepts compact **stateful** or larger **stateless** signatures.
Either mode suffices; this is not a hybrid signature requirement.

| Property | Stateful mode | Stateless mode |
| --- | --- | --- |
| Signature size (raw bytes) | 548–4,619 | 5,777 |
| Signature witness contribution (vB) | 137–1,154.75 | 1,444.25 |
| Persistent signing history | Required to prevent one-time-key reuse | Not required |
| Main trade-off | Smaller signatures; difficult state management | Larger signatures; simpler recovery |

Sizes are from the reviewed draft and exclude the public key (48 bytes; 12 vB
in witness), serialization overhead, and other transaction data. These are
signature-only contributions, not rounded whole-transaction sizes.

## Stateful hash-based signing

The signer must track which one-time keys it has consumed. Reusing one for a
different message can enable forgery, so old backups, cloned signers, and
concurrent signing are security risks.

A seed backup does not recover trustworthy signing history. Neither does scanning
the blockchain: issued signatures may never have confirmed. The draft requires
persisting state before returning a signature and prohibits restoring old
counters. See the [state-management requirements][state] for the full rules.

## Stateless hash-based signing

This mode needs no persistent signing counter. It uses SLH-DSA algorithms with
a **non-standard parameter set** and a budget of 2^40 signatures per public key.
SHRINCS itself is not a NIST-standardized scheme.

If state is lost, uncertain, or exhausted, the signer can still use this mode
under the same public key. It must refuse stateful signing without correct
state. The fallback does not undo damage from prior one-time-key reuse.

## Role in Bitcoin migration

The [cryptography-upgrade proposal](cryptography-upgrade.md) uses SHRINCS as the
post-quantum backup to compact P-521 spending. SHRINCS does not require a
particular [Tripwire](tripwire.md) policy.

[gmaxwell expects](../notes/gmaxwell-p521-migration.md) early use to be mostly
stateless until suitable HSM or hardware-wallet support exists, increasing
competition for migration blockspace.

[STARK aggregation](stark-aggregation.md) could reduce the space these
signatures occupy on chain by sharing one proof across many payments.

[spec]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md
[state]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md#on-managing-state
