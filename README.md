# Bitcoin post-quantum research notes

How could Bitcoin keep signatures small today and protect funds if elliptic-curve
cryptography breaks? These notes compare proposed upgrades and the arguments
behind them. Claims of a classical breakthrough remain unverified.

We recommend exploring this repository with an AI agent. For example, ask:
“Where do sipa and gmaxwell disagree about Tripwire? Cite their original posts.”

[Glossary](GLOSSARY.md) · [Sources](sources.md)

## Proposals

- [Waystone](proposals/waystone.md) — P-521 and optional SHRINCS. Drops mandatory
  Tripwire from the [original design](proposals/cryptography-upgrade.md).
- [Hashcover](proposals/hashcover.md) — Keep secp256k1 and let wallets choose
  whether to use SHRINCS.
- [Golditree](proposals/golditree.md) — Add Decaf448 first and leave hash-based
  signatures to a later soft fork.
- [Practical Quantum Safe Bitcoin (PQSB)](proposals/pqsb.md) — Experimental
  one-time locks under existing Bitcoin rules.
- [STARK aggregation](proposals/stark-aggregation.md) — Replace many post-quantum
  signatures with one proof to save blockspace.

## Design choices

- [Curve selection](proposals/curve-selection.md) — P-521, P-384, Decaf448,
  bk383, bk511, or deferring a replacement.
- [SHRINCS (BIP 363)](proposals/shrincs.md) — Signature sizes, signing state, and recovery.
- [Tripwire](proposals/tripwire.md) — When would Bitcoin disable ECC spending?

## Migration debate

- [Why move off secp256k1 quickly?](notes/secp256k1-migration-urgency.md)
- [Should P2MR allow standalone secp256k1?](notes/standalone-secp256k1.md)
- [sipa: why wallets should prepare backups now](notes/ecc-disabling-expectation.md)
- [gmaxwell: blockspace, fees, and user choice](notes/gmaxwell-p521-migration.md)
