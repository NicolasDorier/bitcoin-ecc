# Should P2MR allow standalone secp256k1?

- **Sources:** [Rob Hamilton and Matt Corallo on X][thread], [Greg Maxwell][maxwell]
  and [Pieter Wuille][wuille] on Delving Bitcoin, December 18, 2026 UTC.
- **Reviewed:** 2026-12-19; selected posts and replies.

[Hashcover](../proposals/hashcover.md) would let a wallet offer two ways to
spend the same output: **secp256k1 OR SHRINCS**. [Waystone](../proposals/waystone.md)
would require a second signature scheme whenever a wallet uses secp256k1.
The dispute is whether wallets should be able to rely on keeping the cheaper
secp256k1 branch hidden.

## Why keep the choice until spending time?

[Maxwell][maxwell] argues that users know more about fees, the value of their
coins and the risk of theft when they spend than when they receive. They
could use secp256k1 for a small payment or, if the risk has grown, spend
through SHRINCS without revealing the secp256k1 branch. Existing output
types offer no such SHRINCS fallback.

## Can wallets keep public keys private?

P2MR puts only a Merkle root on-chain. But a full wallet descriptor can
reveal how to derive the spending scripts and public keys. Reusing an address
can also leave coins behind after a spend reveals the secp256k1 branch.
Because **either branch suffices**, a SHRINCS backup cannot stop someone
who can spend through the exposed branch.

In [their exchange][thread], Hamilton suggests sharing Merkle roots rather
than full descriptors with services that only need to watch for payments.
He sees a privacy benefit. Corallo doubts wallets and users would reliably
change how they share keys and reuse addresses. He also distinguishes that
privacy gain from what observers can learn on-chain when wallets spend
through visibly different scripts.

## What about mempool theft?

Even a fresh address only hides the secp256k1 branch until someone spends
through it. [Tim Ruffing][ruffing] raises the possibility that costly
one-time precomputation could make subsequent key recovery cheap. If it
were also fast enough, a thief could race an unconfirmed spend. This
[scenario remains unverified](secp256k1-migration-urgency.md).

## Does P-521 solve the problem?

Hamilton points out that Waystone allows **P-521 OR SHRINCS**. If P-521
also broke, an exposed P-521 branch would pose the same problem. Waystone
dropped [Tripwire](../proposals/tripwire.md), so proof of a break would
not automatically disable that branch.

Corallo accepts the analogy but judges the near-term risks differently.
He considers the reports about 256-bit curves serious enough to act on
and sees no comparable evidence for P-521. He accepts that another
migration may be necessary.

## Who should decide?

[Maxwell][maxwell] would leave the choice to wallets, without recommending
standalone secp256k1 as the default. [Wuille][wuille] worries that if it
becomes the default, many users could migrate to new addresses while
Bitcoin as a whole remains dependent on secp256k1. [The counterargument][adoption]
is that excluding it may leave some users on Taproot, with an already
visible public key and no SHRINCS fallback.

[thread]: https://x.com/Rob1Ham/status/2133968784478159115
[maxwell]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/67
[wuille]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/66
[ruffing]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/1
[adoption]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/83
