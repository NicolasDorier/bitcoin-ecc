# Design for a Bitcoin cryptography upgrade

- **Source:** [AntoineP's opening post](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1),
  2026-12-07 UTC.
- **Reviewed:** 2026-12-13, including the December 8 secp256k1 hybrid edit.
- **Status:** Superseded by [Waystone](waystone.md) on December 17. The revision
  drops Tripwire and makes SHRINCS backups optional.

## Motivation

The authors want users to migrate once. P-521 would keep everyday signatures
small, while a [SHRINCS](shrincs.md) backup would let users spend if P-521
breaks. They cite a claimed classical breakthrough, unverified here, as a
reason for urgency.

## Proposed construction

A P2MR output commits to a tree of scripts without exposing a Taproot output
key. Each script leaf can require one of these combinations:

| Leaf category | Signature options |
| --- | --- |
| PQC | SHRINCS; SHRINCS + P-521; SHRINCS + P-521 + secp256k1 |
| ECC | P-521; P-521 + secp256k1 |

`+` means all listed signatures are required. This protects against a flaw in
one scheme as long as another holds. Every option using secp256k1 also requires
P-521.

The authors favor [P-521](curve-selection.md) for its larger classical security
margin and existing implementations. It offers no post-quantum protection.

## Tripwire and scope

[Tripwire](tripwire.md) would disable ECC leaves after proof of a P-521 break.
PQC leaves would remain usable, but only if the wallet included a SHRINCS
backup when creating the output. Existing output types are unaffected.

For the main disagreement, see [sipa's case for expected ECC disabling](../notes/ecc-disabling-expectation.md)
and [gmaxwell's case for user choice](../notes/gmaxwell-p521-migration.md).
