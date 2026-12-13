# Design for a Bitcoin cryptography upgrade

- **Source:** [AntoineP's opening post](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1),
  2026-12-07 UTC.
- **Reviewed:** 2026-12-13, including the December 8 secp256k1 hybrid edit.
- **Status:** High-level proposal, not a deployed change.

## Motivation

The authors propose SHRINCS for long-term post-quantum security and P-521 for
compact signatures and familiar ECC workflows. They cite a claimed classical
cryptanalysis breakthrough, unverified here, as a reason for urgency.

## Proposed construction

A P2MR output commits to a tree of scripts with these signature options:

| Leaf category | Signature options |
| --- | --- |
| PQC | SHRINCS; SHRINCS + P-521; SHRINCS + P-521 + secp256k1 |
| ECC | P-521; P-521 + secp256k1 |

`+` denotes a hybrid signature requirement: all listed schemes must authenticate.
There is no secp256k1-only option, nor SHRINCS + secp256k1 without P-521.

Wallets must provide a SHRINCS backup branch so funds remain spendable if ECC
leaves are disabled. The proposal relies on wallets to include that backup.

## Why these components?

- **[SHRINCS](shrincs.md):** Hash-based post-quantum signatures, with a trade-off
  between signature size and signing-state management.
- **P-521:** Compact signatures and a larger classical security margin, but
  not post-quantum protection. The authors favor a standardized curve to ease adoption.
- **Hybrid signature requirements:** Hedge against failures in new schemes or implementations.
- **Separate leaf categories:** Let ECC-only paths be disabled while PQC paths remain usable.
- **P2MR:** Avoids Taproot's exposed ECC output key.

See the [curve-selection overview](curve-selection.md) for competing choices,
and the [opening post](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1)
for SegWit constraints and further rationale.

## Tripwire and scope

[Tripwire](tripwire.md) would disable ECC leaves after proof of a P-521 break.
The authors intend it to establish an expectation of disabling, not detect
attacks: an adversary need not reveal a break.

The proposal concerns the new output type, not freezing existing outputs.
The authors take no group position on that separate question.

For the main disagreement, see [sipa's case for expected ECC disabling](../notes/ecc-disabling-expectation.md)
and [gmaxwell's case for user choice](../notes/gmaxwell-p521-migration.md).
