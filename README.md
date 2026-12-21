# Volhynia

[![CI](https://github.com/ferenczukhq/volhynia/actions/workflows/ci.yml/badge.svg?branch=main&event=push)](https://github.com/ferenczukhq/volhynia/actions/workflows/ci.yml?query=branch%3Amain+event%3Apush)

**An open-source double-entry ledger, specified before it is built.**

Volhynia is a product ledger for financial institutions and fintechs: the system of record for customer balances, fees and settlement positions. This repository holds its design specification: 22 primitives, grouped in four chapters, that state what the ledger guarantees by itself so that no application has to.

| | |
|---|---|
| **Status** | Draft specification, version 0.1 (December 2026) |
| **Implementation** | Skeleton. A placeholder state machine runs on czuk-log, the platform's replicated log, exercised by integration tests in CI. No ledger functionality yet; product implementation will begin once Ferenczuk's U.S. practice is operating. |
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

## Code

The Rust crate in this repository is a skeleton with no ledger functionality. It holds [`Skeleton`](src/lib.rs), a placeholder state machine that counts the commands it receives, and integration tests that run it on [czuk-log](https://github.com/ferenczukhq/platform/tree/main/crates/czuk-log), the replicated log of the [Ferenczuk platform](https://github.com/ferenczukhq/platform): on its [in-memory reference implementation](tests/czuk_log.rs) and on a [three-member cluster over gRPC](tests/local_cluster.rs). The platform is pinned to a specific commit in [`Cargo.toml`](Cargo.toml), so each platform update reaches Volhynia as a deliberate change checked by CI.

Requires Rust 1.88 or later.

```sh
cargo test
```

The `volhynia` command runs the skeleton on a local cluster of three members, so that the skeleton and the platform can be watched working together. Every two seconds it sends a placeholder command, an empty byte string, and prints each member's status: role, epoch, primary, committed and applied positions, state machine version and the members it sees. Ctrl+C stops it.

```sh
cargo run -- local                 # the three members in one process
```

Each member can also run in its own process, talking to the others over gRPC with mutual TLS on `127.0.0.1`, ports 7101 to 7103:

```sh
cargo run -- certs                 # once: certificates in ./local-cluster
cargo run -- node 1 --initialize   # then one member per terminal
cargo run -- node 2
cargo run -- node 3
```

Members keep their log in memory. A member that stops loses it and cannot rejoin the cluster; the others keep going while a majority of the three runs. The certificates are for this local cluster only, and `local-cluster/` is not versioned.

Continuous integration checks formatting, Clippy lints, tests, documentation, the minimum supported Rust version and, with [cargo-deny](https://github.com/EmbarkStudios/cargo-deny), dependency licenses, security advisories and sources.

## Contributing

Comments on the specification are welcome as GitHub issues. Each issue should reference the primitive identifier it concerns (for example, `VOL-1.3`). See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
