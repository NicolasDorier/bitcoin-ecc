# Tripwire

- **Status:** Proposed consensus mechanism, not deployed.
- **Reviewed:** 2026-12-13; selected mailing-list and December forum discussions.

## Overview

Tripwire uses a public key whose private key nobody is expected to know
(a NUMS point). Proving recovery of that private key on-chain would disable
specified ECC spending paths.

In the [original upgrade proposal](cryptography-upgrade.md), a P-521
proof would disable ECC leaves in the new output type. SHRINCS-based leaves
and existing output types would remain usable. The [Waystone revision](waystone.md)
drops Tripwire entirely and leaves opt-in disabling for separate discussion.

Tripwire **is not an early-warning system**: an attacker can keep a break
secret. A separate soft fork could disable ECC paths before Tripwire triggers.
See the [mailing-list proposal](https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U/m/htpzI5r3AgAJ)
for variants.

## Should Tripwire be mandatory for the new output type?

- **Mandatory:** [sipa (Pieter Wuille)](../notes/ecc-disabling-expectation.md)
  wants wallets to prepare backups now to avoid a second mass migration.
  He [argues](https://delvingbitcoin.org/t/the-need-for-an-expectation-of-ecc-disabling-in-new-output-types/3485/20)
  that a public break could destroy confidence even if small outputs remain
  uneconomical to steal.
- **Opt-in:** [gmaxwell](../notes/gmaxwell-p521-migration.md) wants users to
  retain cheap ECC spending when migration fees could consume a small output.
