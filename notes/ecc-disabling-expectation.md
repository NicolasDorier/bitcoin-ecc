# sipa: why new outputs should anticipate ECC disabling

- **Source:** [The need for an expectation of ECC disabling in new output types](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/1),
  sipa (Pieter Wuille), 2026-12-10 UTC.
- **Reviewed:** 2026-12-13; opening post and selected replies from pages 1–2.
- **Scope:** Rationale for the [upgrade proposal's](../proposals/cryptography-upgrade.md)
  non-optional expectation of P-521 disabling, not a deployed rule.

## Central argument

sipa argues that protecting individual outputs is not enough: a cryptographic
scheme still securing substantial value can threaten confidence in the whole
currency. Adding alternatives does not remove that system-wide dependency.

His goal is one migration: move to practical P-521 spending with a precommitted
SHRINCS backup, then disable ECC-only paths if P-521 breaks. Users could spend
through existing PQC branches rather than move every output again. This does
not create missing backups or eliminate spending fees.

## Why make disabling non-optional?

In [reply 3](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/3),
sipa argues that an unrestricted P-521 option would let wallet developers skip
SHRINCS backups, recreating long-term reliance on ECC. The concern is adoption
at scale, not whether expert users can manage their own risk.

Tripwire codifies the expectation that ECC-only paths will be disabled after a
break; a separate soft fork could disable them before it triggers. It is not
an early-warning system. sipa considers advance notice and backup branches to
make disabling non-confiscatory; that conclusion is disputed.

## Objections and responses

- **Opt-in defaults:** [salvatoshi](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/2)
  favors wallet defaults, tooling, and advocacy over mandatory Tripwire.
- **Wallet safeguards:** [fjahr](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/4)
  favors wallet audits over consensus incentives for PQC backup inclusion.
- **Attack economics:** [jamesob](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/14)
  argues that a costly key recovery need not make small outputs economical to
  steal. [sipa](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/20)
  regards demonstrated recovery as enough to destroy confidence in the scheme.
- **Hidden branches:** [sipa](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/23)
  warns that address reuse and xpub sharing undermine their secrecy.

## Scope and related debate

In [reply 9](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/9),
sipa limits this mechanism to P-521 in new outputs, rejects freezing legacy
coins as a Bitcoin policy, and distinguishes systemic risk from individual
risky scripts. He acknowledges that the broader goal needs substantial migration,
without specifying a [success threshold](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/13).

[gmaxwell's critique](gmaxwell-p521-migration.md) also supports P-521, but favors
opt-in disabling and emphasizes fees and user choice. The dispute is about
common disabling rules versus individual flexibility, not simply ECC versus PQC.
