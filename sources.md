# Sources

Review dates are recorded in the linked notes. Dates are UTC.

## Discussions

- [Some Thoughts on Post Quantum Signatures and Scaling Bitcoin](https://www.ethanheilman.com/x/32/index.html) —
  Ethan Heilman, April 7, 2025. [STARK aggregation](proposals/stark-aggregation.md)
  and transaction compression. His [December 5, 2026 follow-up](https://x.com/Ethan_Heilman/status/2129034599057576048)
  discusses a possible signature discount and longer-term aggregation.
- [nopara73 on aggregation and CoinJoin incentives](https://x.com/nopara73/status/2131180679555895507) —
  December 11, 2026. A [follow-up](https://x.com/nopara73/status/2131316255164698796)
  links the argument to Heilman's STARK proposal.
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
- [Curve-selection replies](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/7) —
  December 8: roasbeef on P-521 protocol adaptation, followed by larger k1-style
  curve suggestions and hardware-support arguments.
  [Curve-selection overview](proposals/curve-selection.md), reviewed December 14.
- [Tim Ruffing on P-521 versus a custom curve](https://x.com/real_or_random/status/2130208960867106892) —
  Custom curves are feasible; off-the-shelf implementations motivated P-521
  for a faster transition. Reviewed December 14 in the
  [curve-selection overview](proposals/curve-selection.md).
- [GrapheneOS's reply to Ruffing](https://x.com/GrapheneOS/status/2130951767433048334) —
  Argues NIST provenance would harm adoption and criticizes existing P-384/P-521
  implementation quality. Reviewed December 14 in the
  [curve-selection overview](proposals/curve-selection.md); quality claim not independently verified.
- [Simply Modernized Bitcoin Cryptography](https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/1) —
  Orlovsky, December 9, with [Decaf448 rationale](https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/8)
  on December 10. Selected curve arguments summarized in the
  [curve-selection overview](proposals/curve-selection.md), not a full proposal review.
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

- [Benchmarking SLH-DSA STARK Aggregation](https://groups.google.com/g/bitcoindev/c/0IdqdnlC4Og) —
  remix7531, April 2026. Proof generation and verification times for batches of
  SLH-DSA signatures, discussed in [STARK aggregation](proposals/stark-aggregation.md).
- [RFC 9496: The ristretto255 and decaf448 Groups](https://www.rfc-editor.org/rfc/rfc9496.html) —
  Introduction and Decaf448 group definition reviewed December 14;
  background for the [curve-selection overview](proposals/curve-selection.md).
- [SHRINCS specification](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md) —
  Overview, rationale, and state-management requirements reviewed.
  [SHRINCS summary](proposals/shrincs.md).

## Follow-up references

Linked by the upgrade proposal; not yet reviewed here.

- [Separate leaf types for ECC and PQC scripts](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288) —
  Why separate script-leaf categories.
- [Claimed cryptanalysis breakthrough](https://www.anthropic.com/news/joint-statement-cryptography) —
  Claimed motivation for urgency; unverified here.
