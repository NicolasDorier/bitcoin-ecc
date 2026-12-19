# Sources

Dates are UTC, 2026 unless noted. See the linked notes for review dates and scope.

## Discussions

- [Some Thoughts on Post Quantum Signatures and Scaling Bitcoin](https://www.ethanheilman.com/x/32/index.html) —
  Ethan Heilman, April 7, 2025, with a [December 5, 2026 follow-up](https://x.com/Ethan_Heilman/status/2129034599057576048).
  [STARK aggregation](proposals/stark-aggregation.md).
- [Tripwire mailing-list discussion](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ) —
  Pieter Wuille, June. [Tripwire overview](proposals/tripwire.md).
- [Practical Quantum Safe Bitcoin](https://delvingbitcoin.org/t/practical-quantum-safe-bitcoin/3228) —
  Benedikt Bünz, December 5. [Summary](proposals/pqsb.md) ·
  [Repository](https://github.com/EspressoSystems/PQSB).
- [Cryptography-upgrade design](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1) —
  AntoineP, December 7; edited December 8. [Proposal notes](proposals/cryptography-upgrade.md).
  sipa clarifies [Tripwire](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/3)
  and [backup branches](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/5).
- [Expected ECC disabling in new output types](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1) —
  sipa, December 10. [Rationale and objections](notes/ecc-disabling-expectation.md).
- [Hashcover](https://hashcover.org/) and [opening post](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/1) —
  Website dated December 10; jamesob's post December 11. [Summary](proposals/hashcover.md).
- [nopara73 on CoinJoin incentives](https://x.com/nopara73/status/2131180679555895507)
  and [STARK aggregation](https://x.com/nopara73/status/2131316255164698796), December 11.
- [gmaxwell's Hashcover reply](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12) —
  December 12. [P-521, blockspace, and user choice](notes/gmaxwell-p521-migration.md).
- [Why Bitcoin needs to move off secp256k1 quickly](https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/1) —
  real-or-random, December 12. [Migration under uncertainty](notes/secp256k1-migration-urgency.md).
- [Golditree](https://golditree.org/) — Maxim Orlovsky and LNP/BP Labs.
  [Decaf448 and the Hashgrind roadmap](proposals/golditree.md).
- [Waystone](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/1) —
  sipa, December 17. [Revised design and debate over standalone secp256k1](proposals/waystone.md).
- [Rob Hamilton and Matt Corallo on public-key secrecy](https://x.com/Rob1Ham/status/2133968784478159115),
  December 18. See also [gmaxwell on spend-time choice](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/67)
  and [sipa on systemic risk](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/66).
  [Should P2MR allow standalone secp256k1?](notes/standalone-secp256k1.md)
- [Mr.Hodl and Matt Corallo on X](https://x.com/MrHodl/status/2134271759926898936), December 19 —
  [One-block reorgs, hybrid requirements and migration incentives](notes/standalone-secp256k1.md#what-about-mempool-theft-and-one-block-reorgs).
  See also [neha on hybrid fees](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/76)
  and [ckuemmerle on adoption](https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/83).

### Curve selection

The [curve comparison](proposals/curve-selection.md) also draws on:

- [P-521 integration and hardware support](https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/7) —
  roasbeef and subsequent replies, December 8.
- [Tim Ruffing on P-521 versus a custom curve](https://x.com/real_or_random/status/2130208960867106892)
  and [GrapheneOS's reply](https://x.com/GrapheneOS/status/2130951767433048334)
  on adoption and implementation quality.
- [Simply Modernized Bitcoin Cryptography](https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/1) —
  Orlovsky, December 9, with [Decaf448 rationale](https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/8)
  on December 10.
- [Hashcover and beyond: a three-tier path](https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567/1) —
  reardencode on [bk383 and bk511](proposals/curve-selection.md#bk383-and-bk511),
  December 11, and zipadoodlez's December 12 reply on timing.

## Technical references

- [Benchmarking SLH-DSA STARK Aggregation](https://groups.google.com/g/bitcoindev/c/0IdqdnlC4Og) —
  remix7531, April. [Proving and verification times](proposals/stark-aggregation.md#what-does-proving-cost).
- [RFC 9496: The ristretto255 and decaf448 Groups](https://www.rfc-editor.org/rfc/rfc9496.html) —
  Introduction and Decaf448 definition reviewed December 14.
- [BIP 363: SHRINCS](https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md)
  ([bitcoin/bips PR #2407](https://github.com/bitcoin/bips/pull/2407)) —
  [Signature sizes and state management](proposals/shrincs.md).

## Follow-up references

Linked by the upgrade proposal; not yet reviewed here.

- [Separate leaf types for ECC and PQC scripts](https://delvingbitcoin.org/t/separate-leaf-types-for-ecc-and-pqc-scripts/3288)
- [Claimed cryptanalysis breakthrough](https://www.anthropic.com/news/joint-statement-cryptography)
