# Practical Quantum Safe Bitcoin (PQSB)

- **Source:** [Delving Bitcoin discussion][thread], posted by Benedikt Bünz,
  December 5, 2026; authors: gets, Ben Fisch, and Benedikt Bünz / Espresso Systems.
- **Reviewed:** 2026-12-13; opening post, replies, repository README, and
  explorer size metadata for the example below.
- **Status:** Experimental; uses existing consensus rules. Reported mainnet
  demonstrations and security proofs were not independently verified here.

## Overview

PQSB proposes hash-based one-time locks that work **without a soft fork**.
The cost is an expensive off-chain search for each spend.

The signer uses secret hash preimages to solve a transaction-specific puzzle.
The authors call their method of binding the solution to the transaction
**introspection signatures**. They argue that it can use Bitcoin's ECDSA
checks without relying on ECDLP remaining hard. Ordinary ECDSA signatures
remain vulnerable to quantum attacks.

## Two constructions

| Construction | Relay policy | Example size (raw bytes; vB) |
| --- | --- | --- |
| PQSB-legacy | Nonstandard; needs a cooperating miner | Funding output, 124-bit layout: **9,998 bytes; 9,998 vB** |
| PQSB-segwit | Designed for standard SegWit v0 P2WSH relay | Funding output: **43 bytes; 43 vB**. Example whole spend: **4,444 bytes; 1,173 vB** |

The [example spend][example] uses an earlier 91.42-bit layout, one input and
one P2WPKH output. Only witness data gets a discount. These output and
transaction sizes cannot be compared directly with SHRINCS signature sizes.

The authors report mainnet spends of both variants and ordinary relay for
SegWit. Their [benchmarks][benchmarks] project search times rather than
measuring the full signing process.

## Security and operational limits

- **Never reuse a lock.** Signing two different transactions reveals more
  secrets and invalidates the forgery bound, even if neither confirms.
  Restoring a seed or receiving another payment does not reset the lock.
- **Broadcast exposes secrets.** The authors estimate about 150 bits of
  classical security before disclosure. After broadcast, they target about
  124 bits for the legacy example and 80–96 bits for SegWit variants.
- **Quantum costs remain uncertain.** Grover-style search could reduce those
  costs, and confirmation offers no fixed ten-minute safety window.
- **Implementation limits.** The [repository][repo] warns that the code is
  unaudited and stores secrets in plaintext. The Lean proofs cover mathematical
  bounds, not the Bitcoin scripts themselves.

## Relation to SHRINCS

Unlike PQSB, [SHRINCS](shrincs.md) needs a consensus upgrade for signature
verification. PQSB is distinct from Fireblocks' earlier **PQB** construction.

[thread]: https://delvingbitcoin.org/t/practical-quantum-safe-bitcoin/3228
[repo]: https://github.com/EspressoSystems/PQSB
[benchmarks]: https://github.com/EspressoSystems/PQSB/blob/main/pqai-btc-everything/BENCHMARKS.md
[example]: https://mempool.space/tx/d3bbe6673309c8ab83bd88efaa1fb1752227e9c2c39e7dfbff68839a0a295840
