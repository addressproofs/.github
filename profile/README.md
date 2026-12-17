# AddressProofs

**Non-custodial address proof for crypto:** verify that a customer controls their
self-hosted wallet.

When a customer withdraws to, or deposits from, a wallet they say is their own,
AddressProofs collects the proof and keeps the evidence:

1. **You create a verification** with one API call and send your customer its link.
2. **Your customer signs** a statement made for that one check, in their own wallet
   or hardware device. No funds move, and most wallets need nothing installed. Where
   an address can't sign, a small test payment works instead.
3. **We verify it and call you back** with a signed webhook, and keep a signed
   evidence bundle that anyone can check later.

Message signing works on 100+ networks, including Bitcoin (with Taproot, multisig and
whole-wallet proofs), Ethereum and other EVM networks, Solana, Tron, TON, XRP Ledger,
Cardano, Cosmos chains, Lightning and Monero.

## SDKs

Clients for the AddressProofs API, generated from its OpenAPI description, each with
a helper to check webhook signatures:

| Language | Repository |
|---|---|
| TypeScript / JavaScript | [addressproofs-node](https://github.com/addressproofs/addressproofs-node) |
| Python | [addressproofs-python](https://github.com/addressproofs/addressproofs-python) |
| Go | [addressproofs-go](https://github.com/addressproofs/addressproofs-go) |
| Java | [addressproofs-java](https://github.com/addressproofs/addressproofs-java) |
| .NET (C#) | [addressproofs-dotnet](https://github.com/addressproofs/addressproofs-dotnet) |
| PHP | [addressproofs-php](https://github.com/addressproofs/addressproofs-php) |
| Ruby | [addressproofs-ruby](https://github.com/addressproofs/addressproofs-ruby) |

Each repository starts with a quick start. The packages aren't on the language
registries yet: install from the repository for now (Go: `go get github.com/addressproofs/addressproofs-go`).

The SDKs are open source under the Apache License 2.0. Questions and security reports:
contact@addressproofs.com.
