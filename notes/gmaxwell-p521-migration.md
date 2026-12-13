# gmaxwell: P-521, blockspace, and user choice

- **Source:** [Hashcover discussion, reply 12](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12),
  gmaxwell, 2026-12-12 UTC.
- **Reviewed:** 2026-12-13.
- **Scope:** His critique of the [cryptography-upgrade proposal](../proposals/cryptography-upgrade.md),
  not a summary of [Hashcover](../proposals/hashcover.md).

## Central argument

gmaxwell considers P-521 essential as an option: compact signatures for ongoing
transactions leave more blockspace for other users to migrate to safer outputs.

## Objections to the design

1. **Mandatory Tripwire:** He regards it as unnecessary technical and political
   complexity tied to freeze proposals.
2. **secp256k1 support:** Users should be able to require it alongside new
   schemes, even if he does not share their concern that it could be stronger.
3. **Hidden secp256k1 branch:** Users should retain cheap spending with backup
   alternatives. Migration fees can consume a small output before theft becomes
   economical; he also wants users to retain access on forks that freeze ECC paths.

The proposal's December 8 edit already adds secp256k1 hybrid signature
requirements, but not the standalone hidden branch he requests.

## Blockspace and signing safety

He expects early SHRINCS use to be mostly stateless: safe stateful signing needs
suitable HSM or hardware-wallet support. If high-volume services use large
stateless signatures for everyday transactions, less blockspace remains for
migration.

His size estimates put stateless SHRINCS at about 29 times P-521, or 20 times
P-521 + secp256k1. These are not a complete transaction-throughput model.
He also expects businesses to avoid relying solely on secp256k1 once alternatives
exist, making a compact replacement important.

## Curve choice and opt-in disabling

He opposes inventing a larger k1-style curve: its extra algebraic structure
trades security margin for modest speed, while a new curve adds analysis,
implementation, and patent risks. He favors P-521 with an optional secp256k1
hybrid signature requirement to address distrust of the replacement curve.

He also sketches opt-in Tripwire flags rather than mandatory disabling.
See the [original comment](https://delvingbitcoin.org/t/hashcover-safeguard-ecc-break-with-mimimal-change/3559/12)
for encoding ideas and its separate patent-license notice.

For the opposing policy argument, see [sipa's rationale](ecc-disabling-expectation.md):
optional disabling may leave wallets dependent on ECC without PQC backups.
