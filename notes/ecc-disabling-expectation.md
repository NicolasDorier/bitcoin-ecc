# sipa: why new outputs should anticipate ECC disabling

- **Source:** [The need for an expectation of ECC disabling in new output types](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1),
  sipa (Pieter Wuille), 2026-12-10 UTC.
- **Reviewed:** 2026-12-13; opening post and selected replies from pages 1–2.
- **Update:** On December 17, sipa presented [Waystone](../proposals/waystone.md),
  dropping both Tripwire and the expectation of ECC disabling from the proposal.

## Why plan for disabling now?

sipa argues that if enough bitcoin still depends on ECC, a break could
undermine confidence in the currency, even for users who have migrated.

His goal is one migration. Under the [upgrade proposal](../proposals/cryptography-upgrade.md),
wallets would set up a SHRINCS backup when creating a P-521 output. If P-521
breaks, users could spend through the backup without moving every coin again.

[sipa favors](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/3)
mandatory [Tripwire](../proposals/tripwire.md) because wallets might otherwise
skip the backup. He argues that disabling ECC paths with advance notice and
a backup available would not amount to confiscation. Critics disagree.

## Objections and responses

- **Wallet safeguards:** [salvatoshi](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/2)
  prefers wallet defaults and tooling to mandatory Tripwire.
  [fjahr](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/4)
  favors wallet audits.
- **Attack economics:** [jamesob](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/14)
  argues that a costly key recovery need not make small outputs economical to
  steal. [sipa](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/20)
  regards demonstrated recovery as enough to destroy confidence in the scheme.
- **Hidden branches:** [sipa](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/23)
  warns that address reuse and xpub sharing undermine their secrecy.

## Which outputs are affected?

[sipa](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/9)
limits disabling to P-521 ECC leaves in the new output type and opposes
freezing legacy coins. He says substantial migration is necessary but gives
no [success threshold](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/13).

[gmaxwell](gmaxwell-p521-migration.md) also supports P-521 but favors opt-in
disabling to preserve cheap spending options.
