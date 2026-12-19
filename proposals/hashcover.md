# Hashcover: optional hash-based signatures

- **Sources:** [Proposal website][website] (dated 2026-12-10) and
  [jamesob's opening post][post], 2026-12-11 UTC.
- **Reviewed:** 2026-12-14; website and opening post.
- **Status:** Draft BIPs and experimental implementations. No activation date.

## Proposed construction

Hashcover would add [P2MR](../GLOSSARY.md#output-constructions-and-mechanisms)
outputs and [SHRINCS](shrincs.md) signature verification. Wallets could use
secp256k1, SHRINCS, or both.

Like [Waystone](waystone.md), Hashcover leaves out [Tripwire](tripwire.md)
and makes SHRINCS backups optional. Unlike Waystone, it defers P-521 and
allows standalone secp256k1.

P2MR removes Taproot's exposed output key and key-spending path. But if any
branch allows spending with secp256k1 alone, an attacker who breaks secp256k1
could still use that branch once the script and key are known.

## Authors' rationale

- **Keep secp256k1 available.** Depending on attack costs, it might remain
  useful for small payments, MuSig2, and layer-two protocols. See the
  [debate over keeping that branch hidden](../notes/standalone-secp256k1.md).
- **Leave disabling to a separate decision.** The authors argue that Tripwire
  adds complexity and could force users to pay for large SHRINCS signatures.
- **Defer [curve selection](curve-selection.md).** They suggest studying
  larger Koblitz curves before choosing a replacement.
- **Encourage broad adoption.** SegWit v0 lacks Taproot features, while Taproot
  exposes an ECC key. The authors worry that splitting users across output
  types could hurt privacy and limit access to future Script improvements.

[gmaxwell](../notes/gmaxwell-p521-migration.md) also opposes mandatory
Tripwire but wants P-521 available immediately. [sipa](../notes/ecc-disabling-expectation.md)
argues that optional backups could leave Bitcoin dependent on ECC.

[website]: https://hashcover.org/
[post]: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/1
