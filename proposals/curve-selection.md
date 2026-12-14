# Curve selection in Bitcoin migration proposals

- **Sources:** [Upgrade design][design] and selected replies, December 7–8;
  [Orlovsky's proposal][orlovsky], December 9–10; [Hashcover][hashcover];
  [gmaxwell's reply][maxwell], December 12, 2026 UTC;
  [Tim Ruffing's clarification][ruffing] and [GrapheneOS's reply][grapheneos] on X;
  [reardencode's three-tier proposal][three-tier] and [reply][sequencing], December 11–12.
- **Reviewed:** 2026-12-14; selected arguments, not an implementation audit.
- **Status:** Discussion of proposed choices, not an agreed replacement for
  Bitcoin's deployed secp256k1.

## What is being chosen?

The debate concerns whether to retain secp256k1, add a larger ECC option now,
or defer that choice while introducing [SHRINCS](shrincs.md). Larger curves
can offer more resistance to classical attacks; none of the ECC options here
provides post-quantum protection. The claimed classical breakthrough motivating
the discussion remains unverified here.

Choosing a curve or group does not by itself specify a Bitcoin signature
scheme, wallet derivation rules, or hardware support for those exact operations.

## Candidates and positions

| Choice | Case made in the discussions | Main qualification or objection |
| --- | --- | --- |
| secp256k1 | [jamesob][retain] and [Specter1][hybrid] favor retaining the existing scheme as a hedge alongside new cryptography, using audited code and existing wallet support. | The upgrade authors want a compact spending option that does not depend on secp256k1 remaining secure. Their revised design retains it only in hybrids. |
| P-521 | The [upgrade authors][design] favor the largest standardized prime-field curve to ease adoption and increase the classical security margin. [roasbeef][hardware] emphasizes existing HSM support. | Participants question NIST provenance and the integration cost. Existing curve support does not establish support for the proposed Bitcoin signing scheme. |
| P-384 | The [upgrade rationale][design] considers it as a smaller alternative. | The authors prefer P-521's extra margin to reduce the chance of another near-term migration; they also reject adding P-384 alongside it as unnecessary complexity. |
| A larger k1-style curve | [benthecarman][largerk1] suggests something like “secp512k1” to avoid a NIST curve and stay closer to Bitcoin's current design. | [gmaxwell][maxwell] strongly opposes designing a new curve, citing algebraic structure, review, implementation, and patent risks. The name in the discussion is not an established Bitcoin standard. |
| bk383 and bk511 | [reardencode][three-tier] proposes two larger k1-style curves to keep signatures small if secp256k1 weakens. | Both take longer to verify, especially bk511 on machines without optimized assembly. |
| Decaf448 | [Orlovsky][decaf-choice] favors an existing non-NIST construction supporting Schnorr-style protocols, including MuSig, FROST, and PTLCs. | It would still need Bitcoin-specific signing and wallet integration. Its inclusion is an alternative proposal, not a settled choice. |

Decaf448 is more precisely a prime-order group abstraction, implementable using
edwards448, rather than simply a curve name. [RFC 9496][decaf-rfc] specifies the
group; it does not specify a Bitcoin signature scheme.

## bk383 and bk511

If an attack makes secp256k1 practical to break but larger curves remain
secure, Bitcoin could still use compact Schnorr signatures. [reardencode][three-tier]
proposes bk383 and bk511 for that scenario. Both retain secp256k1's algebraic
structure while using larger fields. Their signatures are much smaller than
[SHRINCS](shrincs.md) signatures, but neither curve is post-quantum secure.

The proposed soft fork would add both curves to Taproot scripts independently
of [Hashcover](hashcover.md) and opt-in [Tripwire](tripwire.md).

bk511 offers a larger classical security margin than bk383 at the cost of
larger signatures and slower verification. In reardencode's benchmarks:

| Curve | Public key (raw bytes) | Schnorr signature (raw bytes) | Verification cost vs. BIP340 |
| --- | --- | --- | --- |
| bk383 | 48 | 96 | 2.2–2.8× |
| bk511 | 64 | 128 | 3.2–3.9× |

Signatures exclude the optional sighash byte. Without optimized assembly,
reardencode estimates that a worst-case block of bk511 checks could take
up to 30% longer to validate than today's worst case.

Wallets would need to distinguish two 48-byte keys: `OP_CHECKSIG` would
treat a SHRINCS key as a bk383 key, leaving the owner unable to sign.
SHRINCS keys belong with `OP_CHECKSHRINCS`.

[zipadoodlez][sequencing] supports drafting the curve proposal but questions
whether to schedule it yet.

## Integration and migration trade-offs

- **Protocol adaptation:** [roasbeef][porting] flags P-521's awkward size for
  nonce generation and BIP32-style derivation. Existing hash constructions
  cannot simply be copied without checking output lengths and bias. He cites
  a past P-521 nonce-generation vulnerability as a warning about implementations,
  not evidence that P-521 itself is broken.
- **Standardization versus provenance:** The upgrade authors cite reported
  recovery of P-521's parameter origins as reassurance. That external claim is
  not independently verified here. Distrust of NIST motivates some alternatives;
  it is not proof of an intentional curve weakness.
- **Established curve versus new design:** gmaxwell argues that k1-style
  algebraic structure buys modest speed at a security cost and is not the
  conservative choice for a new curve. His suggested hedge against distrust
  of P-521 is a hybrid requiring secp256k1 too, rather than inventing a replacement.
- **Implementation availability:** [Tim Ruffing][ruffing] says creating a custom
  curve is “totally doable and not rocket science.” He explains that the proposal
  picked P-521 over a custom curve because off-the-shelf implementations make
  a quick transition easier. This is a deployment rationale, distinct from
  gmaxwell's objections to the algebraic structure of k1-style curves.
- **Adoption and implementation quality:** In [reply to Ruffing][grapheneos],
  GrapheneOS argues that choosing a NIST curve would harm community perception
  and adoption. It also calls off-the-shelf P-384 and P-521 implementations
  in OpenSSL and elsewhere “mostly not good.” The post provides no specific
  implementation analysis; that quality assessment is not verified here.
  These objections challenge whether availability translates into an easier
  transition, rather than demonstrating a weakness in the curves themselves.
- **Add a curve now versus later:** [Hashcover](hashcover.md) would add P2MR
  and SHRINCS without P-521. gmaxwell instead considers a compact larger-curve
  option essential: widespread stateless SHRINCS spending could consume
  blockspace needed for migration. See [his migration argument](../notes/gmaxwell-p521-migration.md).

These are separate decisions from mandatory [Tripwire](tripwire.md) and the
rules for disabling ECC leaves. Supporting P-521 does not imply supporting
mandatory disabling, as gmaxwell's position illustrates.

[design]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/1
[retain]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/6
[hybrid]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/12
[hardware]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/10
[porting]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/7
[largerk1]: https://delvingbitcoin.org/t/design-for-a-bitcoin-cryptography-upgrade/3338/9
[orlovsky]: https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/1
[decaf-choice]: https://delvingbitcoin.org/t/simply-modernized-bitcoin-cryptography/3459/8
[hashcover]: https://hashcover.org/
[maxwell]: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12
[ruffing]: https://x.com/real_or_random/status/2130208960867106892
[grapheneos]: https://x.com/GrapheneOS/status/2130951767433048334
[decaf-rfc]: https://www.rfc-editor.org/rfc/rfc9496.html#section-5
[three-tier]: https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567/1
[sequencing]: https://delvingbitcoin.org/t/hashcover-and-beyond-a-three-tier-path-with-shrincs-bigger-curves-and-tripwires/3567/2
