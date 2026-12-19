# Should P2MR allow standalone secp256k1?

- **Sources:** [Rob Hamilton and Matt Corallo on X][thread], [Greg Maxwell][maxwell]
  and [Pieter Wuille][wuille] on Delving Bitcoin, December 18, 2026 UTC;
  [Mr.Hodl and Corallo on X][hodl], December 19.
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

## What about mempool theft and one-block reorgs?

Even a fresh address only hides the secp256k1 branch until someone spends
through it. [Tim Ruffing][ruffing] raises the possibility that costly
one-time precomputation could make subsequent key recovery cheap. If it
were also fast enough, a thief could race an unconfirmed spend. This
[scenario remains unverified](secp256k1-migration-urgency.md).

[Corallo argues][reorg] that even if the secp256k1 key first appears in a block,
the value at stake could motivate miners to replace that block in a
one-block reorganization. Mr.Hodl doubts a small output would justify
the cost. The block subsidy alone does not settle that question.

[Mr.Hodl][hodl] distinguishes this from spending through **SHRINCS** after a
secp256k1 break. If the secp256k1 branch was still secret, it stays
hidden both in the mempool and in the block. Corallo questions
how often wallets would meet that condition.

## Does P-521 solve the problem?

Hamilton points out that Waystone allows **P-521 OR SHRINCS**. If P-521
also broke, an exposed P-521 branch would pose the same problem. Waystone
dropped [Tripwire](../proposals/tripwire.md), so proof of a break would
not automatically disable that branch.

Corallo accepts the analogy but judges the near-term risks differently.
He considers the reports about 256-bit curves serious enough to act on
and sees no comparable evidence for P-521. He accepts that another
migration may be necessary.

## What can a hybrid requirement enforce?

Mr.Hodl raises the [dummy P-521 key objection][dummy]. In a **secp256k1
AND P-521** hybrid, nodes can verify both signatures but cannot verify
that the wallet kept both private keys secret. As [neha notes][fees],
the wallet still pays for the P-521 signature. The requirement removes
the fee advantage of relying on secp256k1 alone within P2MR.

## What counts as a successful migration?

- **Give more coins a SHRINCS fallback.** Like [Maxwell][maxwell], Mr.Hodl
  wants wallets to retain a cheaper option without making it the default.
  He would offer all three schemes and default to P-521 or SHRINCS. Otherwise,
  fee-sensitive users might stay on P2WPKH or Taproot with no fallback.
- **Move more coins off standalone secp256k1.** Corallo and [Wuille][wuille]
  worry that wallets would routinely choose the cheaper branch. Users could
  then migrate to P2MR while still relying on secp256k1 wherever that
  branch was exposed.

As [ckuemmerle points out][adoption], the outcome depends on how many
users would switch to stronger signatures if the cheaper option were
excluded, and how many would skip P2MR altogether.

[thread]: https://x.com/Rob1Ham/status/2133968784478159115
[hodl]: https://x.com/MrHodl/status/2134271759926898936
[reorg]: https://x.com/TheBlueMatt/status/2134271092693016603
[maxwell]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/67
[wuille]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/66
[ruffing]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/1
[dummy]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/77
[fees]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/76
[adoption]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/83
