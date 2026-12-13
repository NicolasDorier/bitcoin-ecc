# Tripwire

- **Status:** Proposed consensus mechanism, not deployed.
- **Reviewed:** 2026-12-13; selected mailing-list and December forum discussions.

## Overview

Tripwire would disable specified ECC spending paths after an on-chain proof of
key recovery for a designated NUMS point. In the [cryptography-upgrade proposal](cryptography-upgrade.md),
it applies to P-521 ECC leaves; SHRINCS-based PQC leaves remain usable.

Its authors want to establish an expectation of ECC disabling and encourage
wallets to include PQC backups. It is **not an early-warning system**:
an attacker need not publish a proof. A separate soft fork could disable ECC
paths before Tripwire triggers.

The dispute is whether this rule must apply to everyone using the new output
type. Moving into that type remains voluntary; existing output types are unaffected.
See the [mailing-list proposal](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ)
for technical variants.

## Views

| Person | Position | Main points |
| --- | --- | --- |
| [sipa / Pieter Wuille](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1) | Supports mandatory inclusion | Opt-in lets wallets skip PQC backups and preserves system-wide reliance on ECC. Preparing backups now could avoid another mass migration. |
| [gmaxwell](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12) | Rejects mandatory inclusion; sketches opt-in | Sees needless technical and political complexity. Wants users to retain cheap ECC spending when migration fees would consume small outputs. |

sipa also [argues](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/20)
that demonstrated key recovery would destroy confidence even if attacking small
outputs remained uneconomical.

For more context, see [sipa's rationale](../notes/ecc-disabling-expectation.md)
and [gmaxwell's critique](../notes/gmaxwell-p521-migration.md).
