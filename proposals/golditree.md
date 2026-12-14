# Golditree: Decaf448 first, hash-based signatures later

- **Sources:** [Golditree](https://golditree.org/), [draft specifications](https://golditree.org/standards.html)
  and [roadmap](https://golditree.org/roadmap.html).
- **Reviewed:** 2026-12-14; project site and selected sections of the Golditree,
  P2ST and LeafScript drafts in `BP-WG/bips` at `f0a434df688dda169b894e5f37ddb7bd65920ae7`.
- **Status:** Proposed soft forks, not deployed.

Maxim Orlovsky and LNP/BP Labs propose strengthening ECC first to keep
signatures small while hash-based schemes mature. [Hashcover](hashcover.md)
takes the opposite approach: introduce SHRINCS and defer the curve choice.

## What would Golditree change?

[Pay-to-script-tree (P2ST)](https://golditree.org/p2st.html) would commit
to a tree of spending scripts without exposing a public key in the output.
Like P2MR, it has no Taproot key path. Unlike P2MR, it omits the annex and
leaf version and limits Merkle proofs to 64 levels.

Golditree's [LeafScript](https://golditree.org/cryptography.html) would let
wallets require secp256k1, Decaf448, or both. The authors favor Decaf448
for a larger classical security margin without adopting a NIST curve.
Its Schnorr signature takes 112 raw bytes (28 vB in the witness), excluding
the optional sighash byte. **Neither scheme is post-quantum secure.**

The same soft fork would include BIP54 consensus cleanup. Migration would
be voluntary, with no [Tripwire](tripwire.md) or deadline for existing coins.

## Would existing outputs gain a post-quantum backup?

Not automatically. The roadmap targets a second soft fork, **Hashgrind**,
about six months later. It would add stateless SLINKS and stateful SPRINGS
signatures to LeafScript.

Hashgrind could reuse the P2ST address format, but each output commits to
its scripts when funded. A wallet that committed only to ECC signatures
would need to move the coins to add a hash-based spending path.
