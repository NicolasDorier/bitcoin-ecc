# Curve selection in Bitcoin migration proposals

- **Reviewed:** 2026-12-14; [selected discussions](../sources.md#curve-selection).
- **Status:** No agreed replacement for secp256k1.

## What is being chosen?

Should Bitcoin add a larger curve now or wait? Larger curves can offer more
resistance to classical attacks than secp256k1, but none of these ECC options
is post-quantum secure.

[Hashcover](hashcover.md) would introduce [SHRINCS](shrincs.md) and defer
the curve choice. [gmaxwell](../notes/gmaxwell-p521-migration.md) wants P-521
available from the start: large stateless SHRINCS signatures could crowd out
migration transactions. He opposes mandatory [Tripwire](tripwire.md).

## Candidates and positions

| Choice | Why consider it? | Main concern |
| --- | --- | --- |
| secp256k1 | [jamesob][retain] and [Specter1][hybrid] value its audited code and wallet support as a hedge against flaws in new schemes. | The [upgrade authors][design] would allow it only in hybrids so security never depends on it alone. |
| P-521 | The [upgrade authors][design] favor its classical security margin and existing implementations. [roasbeef][hardware] cites HSM support. | Bitcoin-specific signing and key derivation still need work. Some participants distrust NIST curves. |
| P-384 | Smaller than P-521. | The [authors][design] prefer P-521 to reduce the risk of another migration soon. Supporting both adds complexity. |
| Larger k1-style curves | [benthecarman][largerk1] suggests a “secp512k1” to stay close to Bitcoin's design and avoid NIST curves. | [gmaxwell][maxwell] sees security, review, implementation, and patent risks in designing a new curve. |
| [bk383 and bk511](#bk383-and-bk511) | [reardencode][three-tier] proposes two concrete k1-style designs with compact Schnorr signatures. | Verification is slower than BIP340, especially for bk511. |
| Decaf448 | [Orlovsky][decaf-choice] favors an existing non-NIST group that supports MuSig, FROST, and PTLCs. | [RFC 9496][decaf-rfc] defines the group. [Golditree](golditree.md) proposes Bitcoin-specific signing and wallet rules, still in draft. |

## Why P-521 rather than a custom curve?

[Tim Ruffing][ruffing] says a custom curve is feasible, but existing P-521
implementations could speed up migration. Two questions remain:

- **Can wallets reuse existing code?** [roasbeef][porting] warns that P-521's
  unusual size complicates nonce generation and BIP32-style key derivation.
  Developers need to check hash lengths and avoid bias. An HSM that supports
  P-521 may not support Bitcoin's proposed signing scheme.
- **Will users trust it?** The [upgrade authors][design] cite reports tracing
  the origin of P-521's parameters. [GrapheneOS][grapheneos] argues that
  choosing a NIST curve would hurt adoption and questions the quality of
  existing P-384 and P-521 implementations. The parameter history and code
  quality claims remain unverified here.

[gmaxwell][maxwell] argues that k1-style curves trade security for modest speed
gains. For users who distrust P-521, he suggests requiring a secp256k1 signature
alongside it.

## bk383 and bk511

[reardencode][three-tier] proposes keeping secp256k1's algebraic structure
but using larger fields. If secp256k1 breaks and these curves hold up,
users could still spend with signatures much smaller than SHRINCS signatures.
The proposed soft fork would add both curves to Taproot scripts independently
of Hashcover and opt-in Tripwire.

bk511 offers a larger classical security margin than bk383 at the cost of
larger signatures and slower verification. In reardencode's benchmarks:

| Curve | Public key (raw bytes) | Schnorr signature (raw bytes) | Verification cost vs. BIP340 |
| --- | --- | --- | --- |
| bk383 | 48 | 96 | 2.2–2.8× |
| bk511 | 64 | 128 | 3.2–3.9× |

Signatures exclude the optional sighash byte. Without optimized assembly,
reardencode estimates that a worst-case block of bk511 checks could take
up to 30% longer to validate than today's worst case.

Both bk383 and SHRINCS use 48-byte keys. Wallets must use `OP_CHECKSHRINCS`
for SHRINCS: `OP_CHECKSIG` would treat the key as bk383, leaving the owner
unable to sign.

[zipadoodlez][sequencing] supports drafting the curve proposal but questions
whether to schedule it yet.

[design]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1
[retain]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/6
[hybrid]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/12
[hardware]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/10
[porting]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/7
[largerk1]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/9
[decaf-choice]: https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/8
[maxwell]: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12
[ruffing]: https://x.com/real_or_random/status/2130208960867106892
[grapheneos]: https://x.com/GrapheneOS/status/2130951767433048334
[decaf-rfc]: https://www.rfc-editor.org/rfc/rfc9496.html#section-5
[three-tier]: https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567/1
[sequencing]: https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567/2
