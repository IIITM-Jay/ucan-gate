<div align="center">

# 🔐 UCAN-Gate

### EIP-712 & WebAuthn Varsig Profiles · UCAN Receipt Finalization · Verifiable Filecoin Pay Agent Execution

*Let wallet owners delegate narrow, time-bound authority to AI agents — without handing over a private key or an unlimited allowance.*

[![Status](https://img.shields.io/badge/status-Phase%200%20·%20Research%20%26%20Design-orange?style=flat-square)](#-current-status)
[![Program](https://img.shields.io/badge/Filecoin%20PGF-RFP%203-0090FF?style=flat-square)](#-background)
[![Network](https://img.shields.io/badge/network-Filecoin%20Calibration-informational?style=flat-square)](#-roadmap)
[![License: MIT / Apache-2.0](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-blue?style=flat-square)](#-license)
[![Standards](https://img.shields.io/badge/standards-UCAN%20·%20Varsig%20·%20EIP--712%20·%20WebAuthn-8A2BE2?style=flat-square)](#-standards-this-project-builds-on)
[![Languages](https://img.shields.io/badge/langs-TypeScript%20·%20Rust%20·%20Go-lightgrey?style=flat-square)](#-cross-language-conformance)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#-contributing)
[![Open Source](https://img.shields.io/badge/open%20source-100%25-success?style=flat-square)](#-license)

[**Status**](#-current-status) · [**Problem**](#-the-problem) · [**Architecture**](#-architecture) · [**Sequences**](#-sequence-diagrams) · [**Roadmap**](#-roadmap) · [**Security**](#-security-model) · [**Contribute**](#-contributing)

</div>

---

## 📌 Current Status

> **Phase 0 — Ecosystem research, current-system study & architecture design.**
> This repository currently contains design and research material only. **No production code, packages or releases exist yet.** Everything marked *planned* below is a commitment to build and validate, not a claim that it already works.

| | Phase | Focus | State |
|---|---|---|---|
| 🟠 | **Phase 0** | Upstream audit, Filecoin Pay V1 contract study, threat model, architecture | **In progress** |
| ⚪ | Milestone 1 | Signature profiles, `varsig` codec, feasibility matrix | Planned |
| ⚪ | Milestone 2 | Receipt spec contributions, verifier, ledger, conformance vectors | Planned |
| ⚪ | Milestone 3 | Crash-aware execution service and Calibration agent demo | Planned |

**What is happening right now**

- [x] Repository created, dual-licensed (MIT / Apache-2.0)
- [x] High-level architecture and trust boundaries drafted
- [ ] Audit upstream: `ucan-wg/spec`, `invocation`, `receipt`, `go-varsig`, `ucanto`, `rs-ucan`, `fil-forge/ucantone`
- [ ] Verify the deployed Calibration `FilecoinPayV1` ABI, `settleRail` caller permissions and rail state
- [ ] Decide the EVM-address → UCAN identity binding (profile design)
- [ ] Define the single unambiguous EIP-712 ↔ DAG-CBOR mapping
- [ ] Publish the first threat model
- [ ] Open introductory discussion with `ucan-wg` and `fil-forge` maintainers

---

## 🎯 The Problem

Autonomous agents are starting to pay for storage and retrieval on Filecoin. Today, giving an agent that ability usually means one of two bad options:

| Option | Risk |
|---|---|
| Share a raw private key | A buggy or prompt-injected agent can do anything the wallet can |
| Sign a broad ERC-20 / operator allowance | Authority is far wider and longer-lived than the task needs |

[UCAN](https://github.com/ucan-wg/spec) offers attenuable, time-bound, delegable capabilities, but three gaps keep it from mainstream EVM and agent workflows (as identified by Filecoin PGF **RFP 3**):

1. **Wallet-compatible signing** — EVM wallets and Passkeys cannot yet sign UCAN delegations and invocations through a standardized EIP-712 / WebAuthn Varsig profile.
2. **Unfinished receipts** — the UCAN Receipt specification is still a draft, so there is no settled way to record *what an invocation actually did*.
3. **No shared conformance fixtures** — implementations in JS, Rust and Go can silently diverge without common test vectors.

---

## ✅ What UCAN-Gate Is (and Is Not)

| UCAN-Gate **is** | UCAN-Gate **is not** |
|---|---|
| A specification and reference implementation effort | A consumer wallet or production agent platform |
| Wallet-signed, time-bound, attenuated delegations | An on-chain UCAN verifier (verification stays **off-chain**) |
| A service-level budget and replay guard for the invocations *it accepts* | A universal on-chain spending cap over every possible rail participant |
| A receipt lifecycle with independent chain reconciliation | A replacement for existing UCAN work — it refines and tests it |
| Conformance vectors with an honest support matrix | A claim of full JS/Rust/Go compatibility before testing |

> **Trust boundary, stated plainly:** an off-chain UCAN cap is **not** automatically an on-chain cap. The `FilecoinPayV1` contract computes settlement from rail state, rate and epochs. UCAN-Gate enforces limits on the operations *its own service* accepts, reserves budget conservatively, and independently detects and reports what actually settled on-chain.

---

## 🏗 Architecture

### 1 · System block diagram

```mermaid
flowchart TB
    subgraph SIGN["1 · Signing layer (wallet side)"]
        OWNER["👤 Wallet Owner"]
        EVM["EVM wallet<br/>EIP-712 typed data<br/>secp256k1"]
        PASS["Passkey<br/>WebAuthn challenge<br/>P-256"]
    end

    subgraph PROFILE["2 · Profile layer (ucan-gate codec)"]
        VARSIG["Varsig codec<br/>EIP-712 + WebAuthn profiles"]
        DAG["Canonical DAG-CBOR<br/>UCAN delegation + CID"]
    end

    subgraph AGENTL["3 · Agent layer"]
        MCP["🤖 AI agent runtime<br/>MCP tool"]
        INV["Signed UCAN invocation"]
    end

    subgraph GATE["4 · Authorization boundary (ucan-gate service)"]
        VAL["Validate<br/>signature · DID · audience<br/>expiry · revocation · caveats"]
        RES["Atomic reservation<br/>invocation CID dedup + budget"]
        PERSIST["Persist signed raw tx<br/>BEFORE broadcast"]
    end

    subgraph EXEC["5 · Execution boundary"]
        WORKER["Execution worker"]
        PAY["FilecoinPayV1 contract<br/>Calibration"]
        RCPT["Executor-signed<br/>UCAN receipt"]
    end

    subgraph AUDIT["6 · Audit layer"]
        LEDGER["Hash-linked<br/>receipt ledger"]
        RPC["Independent<br/>Filecoin RPC"]
        VERIFY["Receipt verifier"]
        OUT["✅ Verified settlement report"]
    end

    OWNER --> EVM
    OWNER --> PASS
    EVM --> VARSIG
    PASS --> VARSIG
    VARSIG --> DAG
    DAG -->|"attenuated delegation chain"| MCP
    MCP --> INV
    INV --> VAL
    VAL --> RES
    RES --> PERSIST
    PERSIST --> WORKER
    WORKER -->|"submit scoped tx"| PAY
    PAY -->|"tx hash + logs"| WORKER
    WORKER --> RCPT
    RCPT --> LEDGER
    LEDGER --> VERIFY
    RPC --> VERIFY
    VERIFY --> OUT
```

### 2 · Trust boundaries

```mermaid
flowchart LR
    subgraph UNTRUSTED["Untrusted / semi-trusted"]
        A["AI agent<br/>may be buggy or prompt-injected"]
        R1["Single RPC endpoint<br/>may lie or lag"]
    end

    subgraph SERVICE["ucan-gate service (operator-trusted)"]
        B["Authorization boundary<br/>validate + reserve"]
        C["Execution boundary<br/>sign + broadcast + attest"]
    end

    subgraph ONCHAIN["Canonical chain state"]
        D["FilecoinPayV1<br/>rail state + events"]
    end

    subgraph AUDITOR["Independent auditor"]
        E["Verifier<br/>re-checks receipts vs chain"]
    end

    A -->|"UCAN invocation only<br/>never a private key"| B
    B --> C
    C -->|"scoped call"| D
    D -->|"events"| E
    C -->|"signed receipts + checkpoints"| E
    R1 -.->|"cross-check, multiple sources"| E
```

### 3 · Receipt verification pipeline

```mermaid
flowchart TD
    START(["Receipt received"]) --> S1{"Delegation chain valid?<br/>signatures · attenuation · expiry"}
    S1 -->|no| REJ1["❌ Reject: invalid authorization"]
    S1 -->|yes| S2{"Invocation matches<br/>delegation caveats?"}
    S2 -->|no| REJ2["❌ Reject: out-of-scope invocation"]
    S2 -->|yes| S3{"Executor receipt<br/>signature valid?"}
    S3 -->|no| REJ3["❌ Reject: bad attestation"]
    S3 -->|yes| S4{"Tx found on chain?<br/>correct chain ID + contract"}
    S4 -->|no| UNC["⏳ Uncertain: keep reservation"]
    S4 -->|yes| S5{"Succeeded and<br/>in canonical block?"}
    S5 -->|reverted| FAIL["⚠️ Failed outcome recorded"]
    S5 -->|yes| S6{"Confirmation depth<br/>reached?"}
    S6 -->|no| UNC
    S6 -->|yes| S7{"Decoded settlement<br/>consistent with receipt?"}
    S7 -->|no| REJ4["❌ Reject: receipt contradicts chain"]
    S7 -->|yes| OK(["✅ Receipt finalized"])
```

### 4 · Transaction lifecycle (crash-aware)

```mermaid
stateDiagram-v2
    [*] --> RESERVED : invocation accepted
    RESERVED --> SIGNED : build + sign raw tx
    SIGNED --> SUBMITTING : raw tx persisted, broadcast
    SUBMITTING --> UNCERTAIN : timeout or crash
    UNCERTAIN --> SUBMITTING : rebroadcast SAME signed tx
    SUBMITTING --> CONFIRMED : included + depth reached
    SUBMITTING --> FAILED : reverted or dropped
    UNCERTAIN --> FAILED : definitively not executable
    CONFIRMED --> RECEIPT_ISSUED : executor signs receipt
    FAILED --> RELEASED : release reserved budget
    RECEIPT_ISSUED --> [*]
    RELEASED --> [*]
```

> Budget stays **reserved** through `UNCERTAIN`. It is only released when the outcome is definitive.

---

## 🔁 Sequence Diagrams

### A · Delegation with an EVM wallet (EIP-712)

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Wallet Owner
    participant Wallet as EVM Wallet
    participant Codec as varsig-codec
    participant Agent as AI Agent (MCP)

    Owner->>Codec: Choose agent, capability, caveats, expiry
    Codec->>Codec: Build delegation payload
    Codec->>Codec: Derive EIP-712 typed data (domain separated)
    Codec->>Wallet: eth_signTypedData_v4 request
    Wallet->>Owner: Display human-readable fields
    Owner->>Wallet: Approve
    Wallet-->>Codec: secp256k1 signature
    Codec->>Codec: Encode varsig header + canonical DAG-CBOR
    Codec->>Codec: Reconstruct CID and self-verify
    Codec-->>Agent: Signed UCAN delegation
    Note over Owner,Agent: The agent never receives the owner's private key
```

### B · Delegation with a Passkey (WebAuthn)

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Wallet Owner
    participant Browser as Browser / Authenticator
    participant Codec as varsig-codec
    participant Agent as AI Agent (MCP)

    Owner->>Codec: Choose agent, capability, caveats, expiry
    Codec->>Codec: Build delegation payload + challenge digest
    Codec->>Browser: navigator.credentials.get(challenge)
    Browser->>Owner: User presence / verification
    Owner->>Browser: Approve
    Browser-->>Codec: authenticatorData + clientDataJSON + P-256 signature
    Codec->>Codec: Compare decoded challenge to expected digest
    Codec->>Codec: Check origin, RP ID hash, UP and UV flags
    Codec->>Codec: Verify credential binding and reject non-canonical signature
    Codec->>Codec: Encode varsig header + canonical DAG-CBOR
    Codec-->>Agent: Signed UCAN delegation
    Note over Owner,Browser: Passkeys sign a challenge and do not display readable text. Readable display relies on the wallet or UI.
```

### C · Invocation and execution (happy path)

```mermaid
sequenceDiagram
    autonumber
    participant Agent as AI Agent (MCP)
    participant Gate as Authorization Service
    participant Store as Reservation Store
    participant Worker as Execution Worker
    participant Pay as FilecoinPayV1 (Calibration)
    participant Ledger as Receipt Ledger

    Agent->>Gate: Signed UCAN invocation + delegation chain
    Gate->>Gate: Verify signatures, audience, expiry, caveats
    Gate->>Gate: Check revocation
    Gate->>Store: Atomic reserve (invocation CID + budget)
    Store-->>Gate: Reserved
    Gate->>Worker: Execute permitted operation
    Worker->>Worker: Build and sign raw tx
    Worker->>Store: Persist raw tx, sender, nonce, tx hash
    Worker->>Pay: Broadcast transaction
    Pay-->>Worker: Tx hash and inclusion
    Worker->>Worker: Wait for confirmation depth
    Worker->>Worker: Sign UCAN receipt (invocation CID + tx hash + outcome)
    Worker->>Ledger: Append receipt (hash-linked)
    Worker-->>Agent: Receipt
```

### D · Crash recovery (no duplicate payments)

```mermaid
sequenceDiagram
    autonumber
    participant Worker as Execution Worker
    participant Store as Reservation Store
    participant RPC as Filecoin RPC
    participant Pay as FilecoinPayV1

    Worker->>Store: Persist signed raw tx (state SIGNED)
    Worker->>RPC: Broadcast raw tx
    Note over Worker: 💥 Crash before saving the response
    Worker->>Store: On restart, load txs in SUBMITTING or SIGNED
    Worker->>RPC: Query tx hash status
    alt Tx already known or mined
        RPC-->>Worker: Found
        Worker->>Store: Move to CONFIRMED when depth reached
    else Tx unknown
        RPC-->>Worker: Not found
        Worker->>RPC: Rebroadcast the SAME persisted raw tx
        RPC->>Pay: Execute once (same nonce, same hash)
    else RPC sources disagree
        Worker->>Store: Mark UNCERTAIN and keep reservation
    end
    Note over Worker,Store: A new payment tx is never built blindly after a crash
```

### E · Independent audit and reconciliation

```mermaid
sequenceDiagram
    autonumber
    actor Auditor
    participant Verifier as receipt-verifier
    participant Ledger as Receipt Ledger
    participant RPC1 as Filecoin RPC A
    participant RPC2 as Filecoin RPC B

    Auditor->>Verifier: Audit range or delegation
    Verifier->>Ledger: Fetch receipts + authenticated checkpoints
    Verifier->>Verifier: Check hash links and checkpoint signatures
    Verifier->>RPC1: Query canonical events for the rail
    Verifier->>RPC2: Query the same events
    RPC1-->>Verifier: Events A
    RPC2-->>Verifier: Events B
    Verifier->>Verifier: Compare sources and check finality depth
    Verifier->>Verifier: Reconcile ledger against chain events
    Verifier-->>Auditor: Report with matched, missing and unexpected settlements
    Note over Verifier,Auditor: Completeness holds only within the documented ledger and chain-observation model
```

### F · Revocation and expiry race

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Wallet Owner
    participant Gate as Authorization Service
    participant Store as Reservation Store
    participant Worker as Execution Worker

    Owner->>Gate: Publish revocation of delegation
    Gate->>Store: Record revocation (linearization point)
    par Invocation arrives concurrently
        Gate->>Store: Atomic reserve for new invocation
        alt Reserved before revocation was recorded
            Store-->>Gate: Accepted
            Gate->>Worker: Proceed, recorded as pre-revocation
        else Revocation already recorded
            Store-->>Gate: Rejected
            Gate-->>Gate: Return revoked error
        end
    end
    Note over Gate,Store: The ordering rule is defined in the spec and covered by tests
```

---

## 🧩 Planned Deliverables

| # | Deliverable | Package / location | Status |
|---|---|---|---|
| 1 | EIP-712 + WebAuthn Varsig profiles and TypeScript codec | `@ucan-gate/varsig-codec` | 🗓 Planned (M1) |
| 2 | Upstream specification contributions | PRs to `ucan-wg/spec`, `ucan-wg/receipt` | 🗓 Planned (M1–M2) |
| 3 | Receipt verifier, hash-linked ledger, RPC verification | `@ucan-gate/receipt-verifier` | 🗓 Planned (M2) |
| 4 | Cross-language conformance vectors and support matrix | `/vectors`, `/conformance` | 🗓 Planned (M1–M2) |
| 5 | Crash-aware execution service + MCP agent demo on Calibration | `/service`, `/examples/mcp-agent` | 🗓 Planned (M3) |

> Upstream acceptance of PRs depends on maintainers and is **not** promised. The deliverable is review-ready proposals.

---

## 🧪 Cross-Language Conformance

The support matrix is a **deliverable**, not an assumption. Every cell will cite tested versions and evidence.

| Feature | JS `ucanto` | Rust `rs-ucan` | Go `fil-forge/ucantone` |
|---|---|---|---|
| Canonical DAG-CBOR envelope | ❓ to audit | ❓ to audit | ❓ to audit |
| Varsig header handling | ❓ to audit | ❓ to audit | ❓ to audit |
| EIP-712 profile verification | ❓ | ❓ | ❓ |
| WebAuthn profile verification | ❓ | ❓ | ❓ |
| Receipt structures | ❓ | ❓ | ❓ |

**Legend:** ✅ verified native · 🔌 adapter-backed · 🛠 new implementation · ❓ not yet audited

**Priority:** JS and Rust are the core targets. Go is a stretch target if time allows.

---

## 🛡 Security Model

| Threat | Planned mitigation | Status |
|---|---|---|
| Agent compromise or prompt injection | No key access, narrow caveats, short expiry, service-side budget | 🗓 Planned |
| Replay of an invocation | Shared invocation-CID uniqueness constraint across workers | 🗓 Planned |
| Concurrent overspend of service budget | Atomic reservation, uncertain txs keep their reservation | 🗓 Planned |
| Signature confusion across domains | EIP-712 domain separation (chain ID, verifying context), Varsig identification | 🔬 Design |
| WebAuthn misuse | Credential binding, exact challenge equality, origin and RP ID hash checks, UP/UV flags | 🔬 Design |
| Signature malleability | Reject non-canonical ECDSA signatures | 🔬 Design |
| Crash between sign and broadcast | Persist signed raw tx first, rebroadcast only that tx | 🗓 Planned |
| Lying or lagging RPC | Multiple sources, confirmation depth, explicit disagreement state | 🗓 Planned |
| Chain reorganization | Do not finalize receipts before depth, handle reorg in the receipt model | 🗓 Planned |
| Receipt omitted from ledger | Hash-linked ledger + checkpoints reconciled against chain events | 🗓 Planned |
| Revocation races | Defined linearization point, covered by tests | 🔬 Design |

**Explicit non-guarantees**

- No trustless global spending cap over a rail that other permitted parties can settle.
- A receipt is an **executor attestation**, not self-proving settlement. Settlement is checked against chain data.
- Ledger completeness is bounded by the documented trust model.

**What the agent is never given:** the owner's private key, operator approval, or rights to create, modify, terminate, re-rate or withdraw from rails.

---

## ❓ Open Questions (Phase 0)

These are being investigated and are **not** assumed to be true:

1. What are the actual caller restrictions of `settleRail` on the deployed Calibration contract, and does a delegated executor add meaningful authorization value?
2. If `settleRail` is not a good fit, which other `FilecoinPayV1` operation shows real delegation value?
3. What is the cleanest EVM address → UCAN identity binding, given UCAN core's DID requirements?
4. What single, unambiguous mapping connects the EIP-712 digest, canonical DAG-CBOR payload, Varsig header and CID?
5. What is the current state of `ucan-wg/receipt`, and which ambiguities are real?
6. What does each target library already support natively?

---

## 🗺 Roadmap

```mermaid
flowchart LR
    P0["🟠 Phase 0<br/>Research + design<br/>(current)"] --> M1["Milestone 1<br/>Weeks 1-5<br/>Profiles + codec +<br/>feasibility matrix"]
    M1 --> M2["Milestone 2<br/>Weeks 6-10<br/>Receipt spec + verifier +<br/>conformance vectors"]
    M2 --> M3["Milestone 3<br/>Weeks 11-15<br/>Crash-aware service +<br/>Calibration MCP demo"]
    M3 --> POST["Beyond<br/>Maintenance,<br/>upstream follow-ups,<br/>adoption support"]
```

### ✅ What happens next

**Phase 0 (now)**
- Complete the upstream and library audit
- Verify the Calibration `FilecoinPayV1` ABI and caller permissions
- Freeze the identity-binding and mapping design decisions
- Publish the threat model and a first draft of the profile specification
- Reach out to UCAN working group and Filecoin tooling maintainers

**Milestone 1 · Signature profiles, codec, feasibility audit**
- Typed-data schemas for delegations and invocations
- WebAuthn credential binding and validation rules
- `@ucan-gate/varsig-codec` with deterministic vectors
- Published feasibility matrix with evidence
- Specification proposals to `ucan-wg/spec`

**Milestone 2 · Receipt spec and independent verification**
- Receipt provenance, linkage, retries, failed outcomes, key rotation, reorg handling
- `@ucan-gate/receipt-verifier` with ledger and RPC verification
- Conformance vectors and JS/Rust harnesses (Go as stretch)
- Specification proposals to `ucan-wg/receipt`

**Milestone 3 · Crash-aware Calibration demo**
- Authorization and execution service with atomic reservation
- Persistent transaction lifecycle and recovery
- MCP tool, CLI, setup scripts, threat model and developer docs
- Clean-environment reproducible demo

---

## 📦 Planned Repository Layout

```text
ucan-gate/
├── README.md
├── LICENSE-MIT
├── LICENSE-APACHE
├── docs/
│   ├── architecture.md
│   ├── threat-model.md
│   ├── feasibility-matrix.md
│   └── specs/
│       ├── varsig-eip712-profile.md
│       ├── varsig-webauthn-profile.md
│       └── receipt-lifecycle.md
├── packages/
│   ├── varsig-codec/          # @ucan-gate/varsig-codec
│   └── receipt-verifier/      # @ucan-gate/receipt-verifier
├── service/                   # authorization + execution service
├── vectors/                   # JSON + DAG-CBOR conformance fixtures
├── conformance/               # JS / Rust (/ Go) harnesses
└── examples/
    └── mcp-agent/             # Calibration reference flow
```

> Layout is planned and may change as Phase 0 findings land.

---

## 🚀 Getting Started

Not available yet. Installation and quick-start instructions will be added once Milestone 1 ships the first package.

**Want to follow along?** ⭐ Star and 👁 watch the repository, or open a Discussion.

---

## 📚 Background

This work responds to **Filecoin PGF RFP 3 — Bridging UCAN to Mainstream Web3, On-Chain Execution and AI Agents** under the Filecoin Public Goods Funding R&D program. The project is at proposal and design stage.

### Standards this project builds on

| Standard | Role |
|---|---|
| [UCAN specification](https://github.com/ucan-wg/spec) | Capability delegation model |
| [UCAN Invocation](https://github.com/ucan-wg/invocation) | Invoking delegated capabilities |
| [UCAN Receipt](https://github.com/ucan-wg/receipt) | Execution receipts (draft being refined) |
| [Varsig](https://github.com/ucan-wg/go-varsig) | Signature envelope and algorithm identification |
| [EIP-712](https://eips.ethereum.org/EIPS/eip-712) | Typed structured data signing |
| [WebAuthn](https://www.w3.org/TR/webauthn-3/) | Passkey authentication |
| [DAG-CBOR](https://ipld.io/specs/codecs/dag-cbor/spec/) | Canonical serialization |
| [Filecoin Pay](https://docs.filecoin.cloud) | Onchain payment rails (Calibration for the demo) |

---

## 🤝 Contributing

Contributions, reviews and critiques are welcome, especially at this early design stage.

- 💬 Open a **Discussion** for design questions
- 🐛 Open an **Issue** for errors in the specs or threat model
- 🔍 Reviewers from the UCAN, Varsig, Filecoin Pay and WebAuthn communities are especially appreciated

A `CONTRIBUTING.md` and `SECURITY.md` will be added during Milestone 1. Until then, please report suspected security issues privately to the maintainer.

---

## 👤 Author

**Jay Dev Jha** — Protocol & Systems Engineer
GitHub: [@IIITM-Jay](https://github.com/IIITM-Jay) · Website: [sites.google.com/view/jay-dev-jha](https://sites.google.com/view/jay-dev-jha)

Prior work: upstream contributions to [`riscv/riscv-opcodes`](https://github.com/riscv/riscv-opcodes/pulls?q=author%3AIIITM-Jay) and the [`topojson`](https://opam.ocaml.org/packages/topojson/) OCaml package.

---

## 📄 License

Dual-licensed under either of

- [MIT license](LICENSE-MIT)
- [Apache License 2.0](LICENSE-APACHE)

at your option.

---

<div align="center">

**UCAN-Gate** · Phase 0 · Built in the open for the Filecoin ecosystem

</div>
