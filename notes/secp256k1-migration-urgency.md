# Why move off secp256k1 quickly?

- **Source:** [real-or-random's opening post][post], December 12, 2026 UTC.
- **Reviewed:** 2026-12-13; opening post and selected replies from page 1.
- **Scope:** An argument for urgent migration, not proof of a secp256k1 break.
  The reported discoveries and cited external claims remain unverified here.

## Main argument

real-or-random argues that a severe **classical** ECC attack is plausible enough
to justify preparing a migration now. Waiting for certainty risks learning about
the attack through theft, after an orderly migration is no longer possible.
The post does not claim that practical secp256k1 key recovery has been demonstrated.

His reasons for rejecting reassuring assumptions:

- **The attack may not need a quantum computer.** Reported classical
  cryptanalysis would make CRQC timelines irrelevant to this particular threat.
- **“85-bit security” is speculation.** A proposed cube-root attack is one
  hypothesis, not a disclosed algorithm. Operation counts also omit hardware,
  memory, and implementation costs.
- **Cost may be shared across keys.** Expensive curve-wide precomputation could
  make subsequent key recovery cheap. If so, small outputs are not protected
  merely by being worth less than a quoted attack budget.
- **Hidden public keys are not a complete defense.** Address reuse and sharing
  can expose them; spending reveals them before confirmation, potentially
  allowing theft if key recovery is fast enough.
- **Omission is not reassurance.** He considers secp256k1 likely affected because
  it belongs to the suspected class of curves, while acknowledging this is unknown.
  He also cautions that allowing larger curves during a transition is not a
  long-term security guarantee.

His conclusion is about asymmetric risks: accelerated migration has real costs,
but widespread theft could harm all users. Bitcoin's review, activation, wallet
adoption, and coin migration take time even after a proposal exists.

## Urgency does not settle the design

- [jamesob][jamesob] agrees with prioritizing the risk but favors a flexible,
  SHRINCS-only upgrade to minimize collateral changes.
- [AdamISZ][adamisz] warns that action also has costs and that AI labs may
  benefit from the announcements; uncertainty cuts both ways.
- [sjors][sjors] considers a simpler P2MR/ECC upgrade, possibly adding SHRINCS
  later. He distinguishes writing specifications and software quickly from
  deciding to deploy before more evidence is available.

Related: [cryptography-upgrade design](../proposals/cryptography-upgrade.md),
[Tripwire](../proposals/tripwire.md), and
[gmaxwell on migration blockspace](gmaxwell-p521-migration.md).

[post]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/1
[jamesob]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/3
[adamisz]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/5
[sjors]: https://delvingbitcoin.org/t/why-bitcoin-needs-to-move-off-secp256k1-quickly/3588/20
