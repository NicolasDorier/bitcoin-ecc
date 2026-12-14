# STARK aggregation for post-quantum payments

- **Source:** [Ethan Heilman's proposal][article], April 7, 2025.
- **Reviewed:** 2026-12-14; proposal, follow-ups, SLH-DSA benchmark, and
  BIPs 141 and 340 at `c1adae92e056679a24d0849d46a9909e5f3cbf93`.
- **Status:** Proposed transaction type, not deployed in Bitcoin.

## Why aggregate?

A stateless SHRINCS signature takes about **90 times as much space** as a
Schnorr signature. Heilman's non-interactive transaction compression (NTC)
would let users sign independently. A miner would compress input references
and replace the signatures with one [STARK](../GLOSSARY.md#threats-and-cryptography)
proving they all verify. Because nodes check the proof instead of individual
signatures, the signature scheme need not support aggregation itself.

| 100 signatures before aggregation | Raw bytes | [Witness contribution][segwit] (vB) |
| --- | ---: | ---: |
| [BIP340 Schnorr][schnorr] | 6,400 | 1,600 |
| [Stateless SHRINCS](shrincs.md) | 577,700 | 144,425 |

These figures cover signatures alone. Actual savings depend on the proof
size and what else must stay on chain.

[Heilman also suggests][follow-up] an interim discount. It would let more
signatures fit under the block limit but still store every signature in full.

## What does the 76-byte estimate cover?

Heilman counts 2 raw bytes for one input reference and 37 per output
(a 32-byte public key hash and a 5-byte amount). With two outputs, that's
**76 raw bytes per payment**, excluding the shared proof. He gives no virtual
size (vB) for this payment, so the estimate alone cannot predict fees.

## What does proving cost?

Nodes may still relay full transactions, and slow proof generation could
favor larger miners. In a [prototype][bench], remix7531 reported that one
B200 GPU took about 20 minutes to prove 512 SLH-DSA signature checks.
Verifying the proof took 12–15 milliseconds. The benchmark did not measure
compression of complete SHRINCS payments.

## Would aggregation encourage CoinJoins?

[nopara73 argues][incentives] that fee savings from [aggregation][reply]
could encourage users to pool inputs and outputs in a CoinJoin. That depends
on whether joining costs less than paying separately. A miner could share
one proof across separate payments and leave their input-output links visible.

[article]: https://www.ethanheilman.com/x/32/index.html
[follow-up]: https://x.com/Ethan_Heilman/status/2129034599057576048
[incentives]: https://x.com/nopara73/status/2131180679555895507
[reply]: https://x.com/nopara73/status/2131316255164698796
[schnorr]: https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki
[segwit]: https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
[bench]: https://groups.google.com/g/bitcoindev/c/0IdqdnlC4Og
