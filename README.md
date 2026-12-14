# Bitcoin post-quantum research notes

A reference to Bitcoin post-quantum proposals and responses to possible classical
cryptographic breaks. These notes summarize discussions, not endorse proposals.

## Start here

- [Glossary](GLOSSARY.md) — Stable terminology.
- [Sources](sources.md) — Primary discussions and technical references.
- [Design for a Bitcoin cryptography upgrade](proposals/cryptography-upgrade.md) —
  SHRINCS, P-521, hybrid signatures, and a proposed ECC tripwire.
- [SHRINCS](proposals/shrincs.md) — Stateful and stateless hash-based signing,
  recovery safety, and signature sizes.
- [STARK aggregation](proposals/stark-aggregation.md) — Sharing one proof across
  post-quantum payments, the 76-byte estimate, and CoinJoin incentives.
- [Hashcover](proposals/hashcover.md) — P2MR and optional SHRINCS verification,
  retaining secp256k1 without P-521 or mandatory Tripwire.
- [Curve-selection discussions](proposals/curve-selection.md) — P-521, P-384,
  Decaf448, larger k1-style curves, and the case for deferring a replacement.
- [Practical Quantum Safe Bitcoin (PQSB)](proposals/pqsb.md) — Experimental
  no-soft-fork locks, relay constraints, and one-time-use risks.
- [Tripwire](proposals/tripwire.md) — Overview and participants' positions.
- [gmaxwell's response](notes/gmaxwell-p521-migration.md) — Blockspace, signing
  safety, and user choice.
- [sipa's case for expected ECC disabling](notes/ecc-disabling-expectation.md) —
  System-wide risk, wallet incentives, and the opt-in debate.
- [Why move off secp256k1 quickly?](notes/secp256k1-migration-urgency.md) —
  Classical attack uncertainty, shared attack costs, and migration urgency.

## Reading these notes

Proposals are not deployed rules. P-521 offers a larger classical security margin,
not post-quantum protection. Notes identify the sources reviewed; linked
discussions may change, and cited breakthrough claims remain unverified here.
