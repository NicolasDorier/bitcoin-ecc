# Sources

Review dates are recorded in the linked notes. Dates are UTC.

## Discussions

- [Practical Quantum Safe Bitcoin](https://delvingbitcoin.org/t/practical-quantum-safe-bitcoin/3228) —
  Benedikt Bünz, December 5, with follow-up replies.
  [Summary](proposals/pqsb.md) of no-soft-fork constructions and limitations;
  [current repository](https://github.com/EspressoSystems/PQSB).
- [Tripwire mailing-list discussion](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ) —
  Pieter Wuille, June 2026. Proposed trigger and technical variants.
  [Tripwire overview and views](proposals/tripwire.md).
- [Cryptography-upgrade design](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1) —
  AntoineP, December 7; edited December 8. [Proposal notes](proposals/cryptography-upgrade.md).
  sipa clarifies [Tripwire](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/3)
  and [backup branches](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/5).
- [Expected ECC disabling in new output types](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1) —
  sipa, December 10. [Notes](notes/ecc-disabling-expectation.md) on his rationale
  and selected objections.
- [Hashcover](https://hashcover.org/) and [opening post](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/1) —
  Website dated December 10; jamesob's post December 11.
  [Proposal summary](proposals/hashcover.md), reviewed December 14:
  P2MR and optional SHRINCS verification, without P-521 or mandatory Tripwire.
- [gmaxwell's Hashcover reply](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12) —
  December 12. [Notes](notes/gmaxwell-p521-migration.md) on P-521, blockspace,
  and user choice.
- [Why Bitcoin needs to move off secp256k1 quickly](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/1) —
  real-or-random, December 12. [Notes](notes/secp256k1-migration-urgency.md) on
  migration under uncertainty and selected responses.

## Technical references

- [SHRINCS specification](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) —
  Overview, rationale, and state-management requirements reviewed.
  [SHRINCS summary](proposals/shrincs.md).

## Follow-up references

Linked by the upgrade proposal; not yet reviewed here.

- [Separate leaf types for ECC and PQC scripts](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288) —
  Why separate script-leaf categories.
- [Claimed cryptanalysis breakthrough](https://www.anthropic.com/news/joint-statement-cryptography) —
  Claimed motivation for urgency; unverified here.
