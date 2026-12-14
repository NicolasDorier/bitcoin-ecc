# Why move off secp256k1 quickly?

- **Source:** [real-or-random's opening post][post], December 12, 2026 UTC.
- **Reviewed:** 2026-12-13; opening post and selected replies from page 1.
- **Status:** The reported breakthrough remains unverified. The post does
  not claim anyone has demonstrated practical secp256k1 key recovery.

## Why start before there's proof?

real-or-random argues that theft could be the first clear evidence of an
ECC attack that needs no quantum computer. By then it may be too late to
review and activate an upgrade, update wallets, and move coins safely.

- **“85-bit security” is speculation.** A proposed cube-root attack is one
  hypothesis, not a disclosed algorithm. Operation counts also omit hardware,
  memory, and implementation costs.
- **Cost may be shared across keys.** Expensive curve-wide precomputation could
  make subsequent key recovery cheap. If so, small outputs are not protected
  merely by being worth less than a quoted attack budget.
- **Hidden public keys are not a complete defense.** Address reuse and sharing
  can expose them; spending reveals them before confirmation, potentially
  allowing theft if key recovery is fast enough.
- **The attack's scope is unknown.** He suspects secp256k1 falls within the
  affected class of curves. Larger curves might buy time without providing
  lasting protection.

## Urgency does not settle the design

- [jamesob][jamesob] agrees with prioritizing the risk but favors a flexible,
  SHRINCS-only upgrade to minimize collateral changes.
- [AdamISZ][adamisz] warns that action also has costs and that AI labs may
  benefit from the announcements; uncertainty cuts both ways.
- [sjors][sjors] suggests preparing a P2MR/ECC upgrade now, possibly adding
  SHRINCS later. Deployment could wait for more evidence.

Related: [cryptography-upgrade design](../proposals/cryptography-upgrade.md),
[Tripwire](../proposals/tripwire.md), and
[gmaxwell on migration blockspace](gmaxwell-p521-migration.md).

[post]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/1
[jamesob]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/3
[adamisz]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/5
[sjors]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/20
