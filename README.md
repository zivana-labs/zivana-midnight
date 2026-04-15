# zivana-midnight

Privacy and zero-knowledge layer for the Zivana Protocol, written in 
[Compact](https://docs.midnight.network) and deployed on the 
[Midnight Network](https://midnight.network).

This repository contains the shielded smart contracts that make 
covenant terms private by default, generate zero-knowledge proofs 
that distributions executed correctly without revealing the underlying 
figures, and enable selective disclosure to regulators and auditors 
without exposing all protocol data to the public ledger.

---

## What lives here

| Contract | Purpose |
|---|---|
| Covenant state machine | Creates, manages, and transitions covenant state in shielded storage |
| Trust score accumulator | Aggregates public attestation events into a shielded score breakdown |
| Proof-of-threshold circuit | ZK proof that a trust score exceeds a required minimum without revealing the score |
| Distribution proof | ZK proof that a distribution executed correctly according to covenant terms |
| Selective disclosure | Controlled revelation of specific covenant data to authorised parties |

---

## Protocol Context

`zivana-midnight` is the privacy layer of the Zivana Protocol stack:

Cardano (zivana-core)      ← settlement, distribution, token
Midnight (zivana-midnight) ← shielded state, ZK proofs, covenants
Identus (zivana-identity)  ← DID credentials, verifiable attestations

Full protocol documentation: [zivana-docs](https://github.com/zivana-labs/zivana-docs)

---

## Important Note for Developers

Compact is Midnight's domain-specific smart contract language. It does 
not appear in AI coding assistant training data in usable form. All 
contracts in this repository are hand-written against the official 
[Midnight documentation](https://docs.midnight.network).

Do not use AI tools to generate Compact code. The output will be 
syntactically plausible but functionally incorrect.

---

## Development Status

> Phase 0 — Midnight environment verification and first contract prototypes

This repository is under active early development. Midnight mainnet 
launched March 2026. All contracts are being developed and tested 
against Midnight devnet before any mainnet deployment.

---

## Getting Started

Prerequisites:
- [Compact CLI](https://docs.midnight.network) — install via official guide
- Midnight devnet access

```bash
# Clone the repository
git clone https://github.com/zivana-labs/zivana-midnight.git
cd zivana-midnight

# Compile contracts
compact build

# Run tests
compact check
```

Full setup guide: coming in Phase 0 documentation.

---

## Contributing

Read the [contributing guidelines](https://github.com/zivana-labs/.github/blob/main/CONTRIBUTING.md) 
before opening a pull request. All PRs target the `develop` branch.

## Licence

MIT — see [LICENSE](./LICENSE)

---

*Part of [Zivana Labs](https://github.com/zivana-labs) — 
built for Africans, open to the world.*
