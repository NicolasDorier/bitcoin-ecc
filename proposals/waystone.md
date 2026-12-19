# Waystone: P-521 and optional SHRINCS without Tripwire

- **Source:** [Pieter Wuille (sipa) on Delving Bitcoin][post], 2026-12-17 UTC.
- **Reviewed:** 2026-12-19; opening post, selected replies, and [BIP 360][p2mr]
  on script paths at `0920e60638546bbb982dd5f2b7ad21a9f4617ea6`.
- **Status:** Revised proposal, not deployed.

Waystone revises the [December 7 design](cryptography-upgrade.md). It drops
[Tripwire](tripwire.md) and the expectation that Bitcoin will eventually
disable ECC spending. The authors prioritize making P-521 easier to adopt,
even if wallets that skip a post-quantum backup need to migrate again later.
An opt-in Tripwire would be a separate proposal.

## Which signatures could wallets use?

Waystone adopts the [P2MR output construction][p2mr]: a commitment to a tree
of scripts with no Taproot key path. One Tapscript-like leaf type would use
a public key prefix to select one of six signature requirements:

| Base requirement | With an additional secp256k1 signature |
| --- | --- |
| P-521 | P-521 + secp256k1 |
| [SHRINCS](shrincs.md) | SHRINCS + secp256k1 |
| P-521 + SHRINCS | P-521 + SHRINCS + secp256k1 |

`+` requires **all** listed signatures. In a P-521 + SHRINCS hybrid, the
SHRINCS signature also covers the P-521 signature so it cannot be replaced
independently.

## Is a SHRINCS backup the same as a hybrid?

No. A wallet can commit to **separate leaves** for everyday P-521 spending
and a SHRINCS backup. Spending through SHRINCS need not reveal the P-521
script. But the P-521 path stays valid: if it was exposed elsewhere and
P-521 breaks, the backup does not stop someone from using that path.

A **hybrid** requires both signatures on every spend through that path.
An output with only a P-521 leaf has no post-quantum backup. Adding one
requires moving the funds to a new output.

## Why exclude standalone secp256k1?

Unlike [Hashcover](hashcover.md), Waystone allows secp256k1 only in hybrids.
[Wuille argues][risk] that widespread use of standalone secp256k1 could leave
Bitcoin dependent on it even after migration, especially with address reuse.
[darioAnongba counters][choice] that allowing it would help wallets move off
Taproot sooner, hide public keys and add a SHRINCS backup before adopting P-521.

See [Should P2MR allow standalone secp256k1?](../notes/standalone-secp256k1.md)
for the debate over public-key exposure and why Waystone treats P-521 differently.

[post]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/1
[p2mr]: https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki
[risk]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/66
[choice]: https://delvingbitcoin.org/t/waystone-bitcoin-cryptography-upgrade-proposal/3789/8
