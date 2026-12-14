# Curve selection in Bitcoin migration proposals

- **Sources:** [Upgrade design][design] and selected replies, December 7–8;
  [Orlovsky's proposal][orlovsky], December 9–10; [Hashcover][hashcover];
  [gmaxwell's reply][maxwell], December 12, 2026 UTC;
  [Tim Ruffing's clarification][ruffing] and [GrapheneOS's reply][grapheneos] on X;
  [reardencode's three-tier proposal][three-tier] and [reply][sequencing], December 11–12.
- **Reviewed:** 2026-12-14; selected arguments, including both posts in the
  three-tier thread, not a cryptographic or implementation audit.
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
| bk383 and bk511 | [reardencode][three-tier] proposes concrete 383- and 511-bit k1-style curves as a separate, optional soft fork, with compact signatures and a larger ECDLP security margin. | These are draft custom curves, not post-quantum schemes. Parameter selection, implementation cost, and integration need review; the post reports a worst-case validation slowdown for portable bk511 builds. |
| Decaf448 | [Orlovsky][decaf-choice] favors an existing non-NIST construction supporting Schnorr-style protocols, including MuSig, FROST, and PTLCs. | It would still need Bitcoin-specific signing and wallet integration. Its inclusion is an alternative proposal, not a settled choice. |

Decaf448 is more precisely a prime-order group abstraction, implementable using
edwards448, rather than simply a curve name. [RFC 9496][decaf-rfc] specifies the
group; it does not specify a Bitcoin signature scheme.

## bk383 and bk511: a concrete larger-curve proposal

[reardencode's proposal][three-tier] separates Hashcover (P2MR and SHRINCS),
larger curves, and opt-in per-key tripwires into three independently adoptable
soft forks. The curve tier does not require Hashcover: its keys could work in
existing P2TR script paths, or in P2MR if activated. Unlike the original
cryptography-upgrade design, it does not make disabling the new curves mandatory.

The author describes both curves as short Weierstrass curves with `a = 0`,
prime order, cofactor 1, and a GLV endomorphism, matching secp256k1's structure.
He reports a rigid published parameter-selection rule and ECPP primality
certificates. Those claims are not independently checked here; primality alone
would not settle the broader custom-curve security objections above.

The proposed Schnorr scheme follows BIP340 with parity-carrying public keys and
full-width hashing to scalars:

| Curve | Public key (raw bytes) | Signature (raw bytes) |
| --- | --- | --- |
| bk383 | 48 | 96 |
| bk511 | 64 | 128 |

Signature sizes exclude an optional sighash byte and script or transaction
overhead. The spare top bit of each public-key encoding carries the point's
`y` parity. Tapscript's unknown-public-key-length hook would assign these
lengths to `OP_CHECKSIG*`, without new opcodes, leaf versions, or output types.

The author's case is a compact hedge against classical ECDLP progress,
special-purpose hardware, and a quantum attacker able to break secp256k1 but
not yet the larger curves. This is a relative security-margin argument, not
post-quantum protection. Scripts could require these signatures together with
SHRINCS rather than treating either scheme as sufficient alone.

Two integration issues stand out:

- **Verification cost:** The post reports libbkcurves verification at
  2.2–2.8 times BIP340's cost for bk383 and 3.2–3.9 times for bk511.
  Proposed validation-budget charges are 147 and 195 respectively. Without
  the library's assembly, the reported bk511 cost rises to 4.4–5.1 times,
  making a worst-case block take up to about 30% longer to validate than
  today's worst case. These are the author's benchmark claims, not reproduced here.
- **48-byte key overlap:** SHRINCS also uses 48-byte public keys. Wallets must
  keep them with `OP_CHECKSHRINCS*`: under today's `OP_CHECKSIG*` rules they
  are unknown key types accepted with any non-empty signature; under this
  proposal they would instead be interpreted as bk383 keys, for which the
  SHRINCS owner has no corresponding signing secret. The draft does not
  separate the lengths in consensus.

The post reports Core and rbitcoin implementations sharing test vectors; that
is not an independent security audit. In the [thread's reply][sequencing],
zipadoodlez calls the later tiers worth drafting but questions sequencing them
yet, and favors P2MR with SLH-DSA/SPHINCS+ before committing to SHRINCS.
That is a deployment-priority objection, not a curve-specific cryptanalysis.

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
