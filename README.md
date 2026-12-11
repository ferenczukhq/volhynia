# Volhynia

**An open-source double-entry ledger, specified before it is built.**

Volhynia is a product ledger for financial institutions and fintechs: the system of record for customer balances, fees and settlement positions. This repository holds its design specification: 22 primitives, grouped in four chapters, that state what the ledger guarantees by itself so that no application has to.

| | |
|---|---|
| **Status** | Draft specification, version 0.1 (December 2026) |
| **Implementation** | Not started. Implementation in Rust will begin once Ferenczuk's U.S. practice is operating. |
| **Maintainer** | Ferenczuk LLC · [ferenczuk.com](https://ferenczuk.com/open-source/volhynia/) · contact@ferenczuk.com |
| **Related** | [Galicia](https://github.com/ferenczukhq/galicia) (reconciliation) · [Dnipro](https://github.com/ferenczukhq/dnipro) (money movement) |

## Why specify first

A ledger is critical infrastructure. When it is wrong, customers lose access to money they own: the 2024 collapse of Synapse Financial Technologies left roughly 100,000 Americans unable to reach their deposits while partner-bank records and the middleware ledger disagreed. Institutions that will rely on a ledger should be able to read exactly what it promises before any code exists, and to hold the code to those promises later.

## The specification

| Chapter | Primitives | File |
|---|---|---|
| 1. Correctness and integrity | Double-entry · Atomic transactions · Idempotency · Safe concurrency · Consistent reads · Funds provenance | [spec/01-correctness-and-integrity.md](spec/01-correctness-and-integrity.md) |
| 2. Structure and modeling | Hierarchical accounts · Aggregation · Multi-asset accounts · Balances and volumes · Exact integers · Accounting classes | [spec/02-structure-and-modeling.md](spec/02-structure-and-modeling.md) |
| 3. History and time | Tamper-evident log · Two times · Point-in-time balances · Versioned posting rules · Reversals | [spec/03-history-and-time.md](spec/03-history-and-time.md) |
| 4. Control and governance | Balance policies · Actor attribution · Metadata · Schema enforcement · Books | [spec/04-control-and-governance.md](spec/04-control-and-governance.md) |

Start with [spec/00-conventions.md](spec/00-conventions.md) for the terms, identifiers and keywords used throughout. Definitions are collected in [GLOSSARY.md](GLOSSARY.md).

## Scope

Volhynia is a **product ledger**: it records customer-facing balances and the movements between them. It is not a general ledger, and it does not replace one; every account carries an accounting class so its entries can be mapped to the general ledger cleanly. The storage engine underneath is deliberately left open: the guarantees are stated at the product layer, so they must hold on any engine that implements them.

## How it fits with the other projects

- **Dnipro** runs the flows that move money and records every movement in Volhynia.
- **Galicia** reads Volhynia balances on a schedule and checks them against each other and against cash held at banks.

## Contributing

Comments on the specification are welcome as GitHub issues. Each issue should reference the primitive identifier it concerns (for example, `VOL-1.3`). See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
