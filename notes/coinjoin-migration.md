# CoinJoin migration in Wasabi

- **Source:** [Wasabi discussion #15370][discussion], Lucas Ontivero
  (lontivero), 2026-12-11.
- **Reviewed:** 2026-12-14. WalletWasabi `d4f207e46749`, NWabiSabi 1.3.1
  `295eb9fd6122`, SHRINCS draft `aba7b302fbd9`, Bitcoin Core `65800c81b1aa`.
- **Scope:** A wallet implementation example. The SHRINCS spends below are
  hypothetical. Wasabi's [supported script types][types] exclude P2MR.

Ontivero asks whether larger signatures would prevent large CoinJoins.
Under the [proposed upgrade](../proposals/cryptography-upgrade.md#proposed-construction),
a CoinJoin spending existing P2WPKH inputs could create P2MR outputs
without including any SHRINCS signatures. Those signatures would appear
when a later transaction spends the outputs through a SHRINCS path.

## Two size limits

Assume each input carries one [stateless SHRINCS signature][spec] in its
witness. Under [BIP 141][segwit], its 5,777 raw bytes contribute **1,444.25 vB**
before rounding the whole transaction.

- **Input registration.** Wasabi [allocates][allocation] at most
  [255 vB][cap] per registered input and [rejects][check] inputs whose
  estimated size exceeds that budget. The signature alone exceeds it, even
  in a small round.
- **Transaction relay.** At Wasabi's [default maximum of 100 inputs][count],
  the signatures alone total 577,700 raw bytes and contribute **144,425 vB**.
  Bitcoin Core's [standard relay policy][policy] limits the whole
  transaction to [100,000 vB][limit]. Exceeding this limit does not by
  itself make a transaction invalid under consensus rules.

Smaller rounds can help with relay, but the coordinator would still need
to change its per-input budget for stateless spends. The smallest
[stateful SHRINCS](../proposals/shrincs.md) signature contributes 137 vB
(548 raw bytes in the witness). A coordinator that budgets for this
minimum risks running out of space if a signer needs the stateless fallback.

## Coordination also uses secp256k1

[WabiSabi][wabisabi] uses anonymous credentials so participants can register
outputs without telling the coordinator which inputs funded them. Its
[credential issuer][issuer] uses [secp256k1][mac] off-chain. Changing how
Bitcoin inputs are signed leaves that dependency in place, even for a round
that fits both size limits.

[discussion]: https://github.com/orgs/WalletWasabi/discussions/15370
[types]: https://github.com/WalletWasabi/WalletWasabi/blob/master/WalletWasabi/WabiSabi/Coordinator/WabiSabiConfig.cs#L112-L114
[spec]: https://github.com/SHRINCS/shrincs-bip/blob/main/SHRINCS.md#overview
[segwit]: https://bips.dev/141/
[allocation]: https://github.com/WalletWasabi/WalletWasabi/blob/master/WalletWasabi/WabiSabi/Coordinator/Rounds/RoundParameters.cs#L40-L42
[cap]: https://github.com/WalletWasabi/WalletWasabi/blob/master/WalletWasabi/WabiSabi/ProtocolConstants.cs#L6
[check]: https://github.com/WalletWasabi/WalletWasabi/blob/master/WalletWasabi.Coordinator/WabiSabi/Arena.Partial.cs#L90-L93
[count]: https://github.com/WalletWasabi/WalletWasabi/blob/master/WalletWasabi/WabiSabi/Coordinator/WabiSabiConfig.cs#L72
[limit]: https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.h#L37-L38
[policy]: https://github.com/bitcoin/bitcoin/blob/master/src/policy/policy.cpp#L107-L115
[wabisabi]: https://github.com/WalletWasabi/NWabiSabi#readme
[issuer]: https://github.com/WalletWasabi/NWabiSabi/blob/master/csharp/WabiSabi/CredentialIssuer.cs#L275
[mac]: https://github.com/WalletWasabi/NWabiSabi/blob/master/csharp/WabiSabi/Crypto/Mac.cs#L1-L25
