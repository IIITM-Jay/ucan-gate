<div align="center">

# UCAN-Gate

### EIP-712 & WebAuthn Varsig Profiles · UCAN Receipt Finalization · Verifiable Filecoin Pay Agent Execution

*Let wallet owners delegate narrow, time-bound authority to AI agents without handing over a private key or an unlimited allowance.*

[![Status](https://img.shields.io/badge/status-Phase%200%20·%20Research%20%26%20Design-orange?style=flat-square)](#-current-status)
[![Program](https://img.shields.io/badge/Filecoin%20PGF-RFP%203-0090FF?style=flat-square)](#-background--standards)
[![Network](https://img.shields.io/badge/network-Filecoin%20Calibration-informational?style=flat-square)](#-documentation-index)
[![License: MIT / Apache-2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue?style=flat-square)](#-author--license)
[![Languages](https://img.shields.io/badge/langs-TypeScript%20·%20Rust%20·%20Go-lightgrey?style=flat-square)](#-documentation-index)

[**Live Overview**](https://iiitm-jay.github.io/ucan-gate/) · [**Architecture**](docs/ARCHITECTURE.md) · [**Security Model**](docs/SECURITY.md) · [**Conformance**](docs/CONFORMANCE.md) · [**Roadmap**](docs/ROADMAP.md)

</div>

---

## Current Status

> **Phase 0 — Ecosystem research, current-system study & architecture design.**  
> This repository currently contains design, threat-modeling, and specification material only. No production packages or releases exist yet.

| Phase | Focus | Budget | State |
| :--- | :--- | :--- | :--- |
| **Phase 0** | Upstream UCAN audit, `FilecoinPayV1` Calibration study, threat model | — | **In progress** |
| **Milestone 1 (W1–W5)** | EIP-712 & WebAuthn `varsig` profiles, codec, JS/Rust/Go matrix | $9,000 USDC | Planned |
| **Milestone 2 (W6–W10)** | `ucan-wg/receipt` PRs, receipt verifier, ledger, conformance vectors | $10,000 USDC | Planned |
| **Milestone 3 (W11–W15)** | Crash-aware execution service & Calibration MCP agent demo | $9,000 USDC | Planned |

---

## The Problem & Scope

Giving autonomous AI agents access to Filecoin Pay rails today forces unsafe tradeoffs: either sharing raw wallet keys or granting broad ERC-20 / operator approvals. **UCAN-Gate** addresses three concrete gaps targeted under **FIL-PGF RFP 3**:

| Ecosystem Gap | UCAN-Gate Deliverable | Explicit Trust Boundary |
| :--- | :--- | :--- |
| **Wallet & Passkey Signing** | Deterministic EIP-712 (`secp256k1`) and WebAuthn (`P-256`) `varsig` profiles + `@ucan-gate/varsig-codec` | UCAN verification stays **off-chain**; no Solidity UCAN verifier is added |
| **Draft Receipt Lifecycle** | Review-ready PRs to `ucan-wg/receipt` + `@ucan-gate/receipt-verifier` | Executor receipts are attestations, reconciled against canonical Filecoin RPC logs |
| **Concurrency & Drift** | Atomic service budget reservation, pre-broadcast tx persistence & JS/Rust/Go test vectors | Enforces service-level limits; does not claim a global cap if others settle a rail directly |

---

## System Architecture

![UCAN-Gate System Architecture](docs/diagrams/01-system-architecture.png)

* **Full Sequence Diagrams:** See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for EIP-712 signing, WebAuthn challenge verification, crash recovery, and revocation race linearization.
* **Crash-Safe Lifecycle:** See [docs/diagrams/02-tx-lifecycle.png](docs/diagrams/02-tx-lifecycle.png) and [docs/diagrams/03-verification-pipeline.png](docs/diagrams/03-verification-pipeline.png).

---

## Documentation Index

| Document | Contents |
| :--- | :--- |
| **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** | Two-boundary architecture, 6 sequence diagrams (EIP-712, WebAuthn, happy path, crash recovery, audit, revocation race) |
| **[docs/SECURITY.md](docs/SECURITY.md)** | 11-threat security matrix, explicit non-guarantees, and agent privilege exclusions |
| **[docs/CONFORMANCE.md](docs/CONFORMANCE.md)** | JS (`ucanto`), Rust (`rs-ucan`), and Go (`fil-forge/ucantone`) audit matrix & planned test vectors |
| **[docs/ROADMAP.md](docs/ROADMAP.md)** | Phase 0 open questions, 15-week milestone breakdown, and 12-point acceptance checklist |
| **[docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md)** | RFP 3 baseline assessment and ecosystem context |
| **[docs/METHODOLOGY.md](docs/METHODOLOGY.md)** | Cryptographic profile rules and state-machine invariants |

---

## Background & Standards

Built for **Filecoin PGF RFP 3 — Bridging UCAN to Mainstream Web3, On-Chain Execution and AI Agents**, extending:
* [ucan-wg/spec](https://github.com/ucan-wg/spec), [ucan-wg/invocation](https://github.com/ucan-wg/invocation), [ucan-wg/receipt](https://github.com/ucan-wg/receipt), and [ucan-wg/go-varsig](https://github.com/ucan-wg/go-varsig)
* [EIP-712](https://eips.ethereum.org/EIPS/eip-712), [WebAuthn Level 3](https://www.w3.org/TR/webauthn-3/), [DAG-CBOR](https://ipld.io/specs/codecs/dag-cbor/spec/), and [Filecoin Pay](https://docs.filecoin.cloud)

---

## Author & License

**Jay Dev Jha** — Protocol & Systems Engineer · GitHub: [@IIITM-Jay](https://github.com/IIITM-Jay) · Portfolio: [sites.google.com/view/jay-dev-jha](https://sites.google.com/view/jay-dev-jha)

Dual-licensed under **[MIT](LICENSE-MIT)** or **[Apache-2.0](LICENSE-APACHE)** at your option.
