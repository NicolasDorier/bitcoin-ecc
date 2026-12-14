# STARK aggregation for post-quantum payments

- **Source:** [Ethan Heilman's proposal][article], April 7, 2025.
- **Reviewed:** 2026-12-14, including the [SLH-DSA benchmark][bench],
  [Heilman's follow-up][follow-up] and [nopara73's argument][incentives].
- **Status:** Research proposal for a new transaction type. Not deployed in Bitcoin.

## Why aggregate?

In Heilman's [non-interactive transaction compression][article] (NTC), users
sign independently. A miner compresses input references and replaces the
individual signatures with one [STARK](../GLOSSARY.md#threats-and-cryptography)
proving that they all verify. Nodes check the proof. This can work even
when the signature scheme has no native way to combine signatures.

The larger the signatures, the more blockspace a shared proof can save.
For example, a batch of stateless SHRINCS signatures contains about 90 times
as much signature data as the same number of Schnorr signatures.

| 100 signatures before aggregation | Raw bytes | [Witness contribution][segwit] (vB) |
| --- | ---: | ---: |
| [BIP 340 Schnorr][schnorr] | 6,400 | 1,600 |
| [Stateless SHRINCS](shrincs.md) | 577,700 | 144,425 |

These totals exclude keys, serialization and other transaction data. The
net saving depends on the proof size and the data it still needs on chain.

[Heilman distinguishes][follow-up] a possible interim signature discount
from longer-term aggregation. A discount lets more signatures fit under the
block limit while leaving their full bytes in the block.

## What does the 76-byte estimate cover?

Heilman's example counts **76 raw bytes per compressed payment** with one
input and two outputs. It allows 2 bytes for the input reference and 37 for
each output (a 32-byte public key hash and a 5-byte amount). It assigns no
blockspace cost to the shared proof. The article gives no virtual size (vB)
for this payment, so the estimate alone cannot establish a fee multiplier.

Nodes may still relay full transactions before compression. Slow proof
generation could also favor larger miners. In a separate [prototype][bench],
remix7531 reported that proving 512 SLH-DSA signature checks took about
20 minutes on one B200 GPU. The experiment covered signature verification
alone. It leaves the cost of compressing whole SHRINCS payments open.

## Would aggregation encourage CoinJoins?

[nopara73 argues][incentives] that the larger potential fee savings could
make simple CoinJoins commonplace and [points to STARKs][reply] as one
way to aggregate. Heilman also discusses combining payments before relay.

The incentive depends on whether users pay less by pooling their inputs
and outputs in one transaction. A miner could also prove separate payments
together while leaving their input-output links visible. Sharing a proof
alone guarantees neither a fee advantage for joining nor CoinJoin privacy.

[article]: https://www.ethanheilman.com/x/32/index.html
[follow-up]: https://x.com/Ethan_Heilman/status/2129034599057576048
[incentives]: https://x.com/nopara73/status/2131180679555895507
[reply]: https://x.com/nopara73/status/2131316255164698796
[schnorr]: https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki
[segwit]: https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
[bench]: https://groups.google.com/g/bitcoindev/c/0IdqdnlC4Og
