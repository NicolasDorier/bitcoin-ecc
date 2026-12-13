# Hashcover: additive post-quantum spending

- **Sources:** [Proposal website][website] (dated 2026-12-10) and
  [jamesob's opening post][post], 2026-12-11 UTC.
- **Reviewed:** 2026-12-14; website and opening post, not an implementation audit.
- **Status:** Proposal with draft BIPs and experimental implementations;
  not a deployed Bitcoin rule. Opcode format and execution semantics remain provisional.

## Proposed construction

Hashcover proposes two changes: [P2MR](../GLOSSARY.md#output-constructions-and-mechanisms)
outputs and [SHRINCS](shrincs.md) signature verification in a familiar Script
environment. It retains secp256k1 spending and lets wallets choose how to combine
it with hash-based signatures.

Unlike the [cryptography-upgrade design](cryptography-upgrade.md), it adds
neither P-521 nor mandatory [Tripwire](tripwire.md), and does not require every
output to have a SHRINCS backup branch. It does not propose disabling existing
output types.

P2MR hides the script tree behind a hash, removing Taproot's exposed ECC output
key and key-spending path. That alone is not post-quantum spending protection:
the selected script must require a secure signature scheme, and an available
ECC-only alternative remains a possible attack path.

## Authors' rationale

The authors favor a small, additive upgrade rather than coupling hash-based
signatures to new curves or common disabling rules:

- **Keep ECC optionality:** They argue that weakened secp256k1 might remain useful
  for some values and applications, including MuSig2 and layer-two constructions.
  This depends on the nature and cost of any break, not merely its existence.
- **Avoid mandatory disabling:** They object to Tripwire's complexity and the
  possibility of forcing users into large SHRINCS witnesses. Their freezing
  analogy is disputed; the other design's Tripwire concerns its new ECC leaves,
  not existing outputs.
- **Evaluate replacement curves separately:** They regard P-521 as unnecessary
  for this upgrade and suggest studying larger Koblitz curves, without choosing one.
- **Make the new output broadly usable:** They argue that staying on old output
  types has costs: SegWit v0 lacks Taproot functionality, while Taproot exposes
  an ECC output key. They also warn of privacy fragmentation and the possibility
  that future script improvements would target only the newest output type.
  Those latter concerns are predictions, not consensus restrictions.

## Scope and open work

The roadmap is to develop implementations and BIPs, test them, then wait for
more information and community consensus. The [website][website] links the
drafts, implementations, and SHRINCSnet signet; it gives no activation date.
SHRINCS signing-state and recovery risks still apply.

[gmaxwell's reply](../notes/gmaxwell-p521-migration.md) is a separate position:
he shares objections to mandatory Tripwire but favors offering P-521. For the
case that optional backups leave a system-wide ECC dependency, see
[sipa's rationale](../notes/ecc-disabling-expectation.md).

[website]: https://hashcover.org/
[post]: https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/1
