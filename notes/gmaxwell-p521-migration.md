# gmaxwell: P-521, blockspace, and user choice

- **Source:** [Hashcover discussion, reply 12](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12),
  gmaxwell, 2026-12-12 UTC.
- **Reviewed:** 2026-12-13.

## Why offer P-521?

In his [Hashcover](../proposals/hashcover.md) reply, gmaxwell argues that
compact P-521 signatures for everyday payments would leave more blockspace
for other users to migrate.

He expects businesses to avoid relying on secp256k1 alone once alternatives
exist. But until hardware wallets or HSMs can safely track signing state, he
expects most [SHRINCS](../proposals/shrincs.md) signers to use stateless mode.
He puts the size cost at roughly 29 times that of P-521, or 20 times that of
P-521 + secp256k1. These ratios alone do not predict transaction throughput.

He opposes designing a larger k1-style curve. In his view, its algebraic
structure trades security for modest speed gains, and a new curve adds
review, implementation, and patent risks.

## What should users control?

- **Hybrid signatures.** Users who distrust P-521 should be able to require
  secp256k1 too. The December 8 [upgrade revision](../proposals/cryptography-upgrade.md)
  already allows this.
- **A hidden secp256k1-only branch.** The revision omits this cheaper spending
  option. He argues that migration fees could consume a small output long
  before stealing it becomes economical.
- **Opt-in Tripwire.** He sees mandatory disabling as technically and
  politically costly. His [reply](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12)
  sketches opt-in flags and includes a patent-license notice.

[sipa](ecc-disabling-expectation.md) argues that opt-in disabling could leave
wallets dependent on ECC without post-quantum backups.
