# Practical Quantum Safe Bitcoin (PQSB)

- **Source:** [Delving Bitcoin discussion][thread], posted by Benedikt Bünz,
  December 5, 2026; authors: gets, Ben Fisch, and Benedikt Bünz / Espresso Systems.
- **Reviewed:** 2026-12-13; opening post, replies, and current repository README.
- **Status:** Experimental; uses existing consensus rules. Reported mainnet
  demonstrations and security proofs were not independently verified here.

## Overview

PQSB aims to authorize transactions with hash-based one-time locks **without a
soft fork**. Compatibility with existing Script comes at the cost of expensive
off-chain search and strict limits on lock reuse.

The signer uses secret hash preimages to solve a transaction-specific puzzle.
Existing signature-checking operations bind the solution to the transaction;
the authors call this **introspection signatures**. They argue that verification
can use ECDSA operations without relying on ECDLP remaining hard. This does not
make ordinary ECDSA signatures quantum-safe.

## Two constructions

Figures below are from the forum post; repository configurations have since changed.

| Construction | Relay policy | Main trade-off |
| --- | --- | --- |
| PQSB-legacy | Nonstandard; needs a cooperating miner | Roughly 10 KB funding output; higher reported forgery resistance |
| PQSB-segwit | Designed for standard SegWit v0 P2WSH relay | Small funding output; roughly 1.1–1.2 kvB spends; lower reported forgery resistance |

A valid transaction need not qualify for ordinary relay. The authors report
mainnet spends of both constructions, including ordinary relay for SegWit variants.
For signing costs, consult the [benchmarks][benchmarks]: search-time projections
are not measured end-to-end signing times.

## Security and operational limits

- **Experimental code:** The repository warns that it is unaudited and stores
  secrets in plaintext. It is not ready to secure large sums.
- **No lock reuse:** Signing two distinct transactions under one lock reveals
  more secrets and invalidates the stated forgery bound, even if neither confirms.
  Seed recovery does not make reuse safe; neither does receiving another payment
  at an already-spent lock.
- **Security changes on disclosure:** The post estimates roughly 150-bit classical
  security before disclosure, versus forgery targets around 124 bits for a legacy
  configuration and 80–96 bits for SegWit configurations after broadcast.
- **Quantum costs are uncertain:** Those classical figures are not quantum
  guarantees. Grover-style search remains relevant, and confirmation provides
  no fixed ten-minute safety window.
- **Limited proof scope:** The Lean formalizations cover mathematical bounds,
  not end-to-end correctness of the Bitcoin scripts.

## Relation to SHRINCS

PQSB is presented as a stopgap using existing rules. [SHRINCS](shrincs.md) instead
needs a consensus upgrade to enable dedicated post-quantum signature verification.
PQSB is distinct from the earlier Fireblocks **PQB** construction.

See the [current repository][repo] for the paper, code, and formalizations.

[thread]: https://delvingbitcoin.org/t/practical-quantum-safe-bitcoin/3228
[repo]: https://github.com/EspressoSystems/PQSB
[benchmarks]: https://github.com/EspressoSystems/PQSB/blob/main/pqai-btc-everything/BENCHMARKS.md
