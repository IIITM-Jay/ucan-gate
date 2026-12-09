# Development Roadmap, Open Questions & Acceptance Criteria

## 1. Phase 0 Open Questions (Currently Under Investigation)

1. What are the exact caller restrictions of `settleRail` on the deployed Calibration `FilecoinPayV1` contract, and where does a delegated executor add clear authorization value?
2. Which `FilecoinPayV1` operation best demonstrates attenuated delegation without requiring broad operator privileges?
3. What is the cleanest EVM wallet address to UCAN identity binding given UCAN core's `did:key` rules?
4. What single unambiguous mapping connects the EIP-712 digest, canonical DAG-CBOR payload, `varsig` header, and CID?
5. Which receipt lifecycle ambiguities in `ucan-wg/receipt` require specification PRs first?
6. Which primitives already exist natively in `ucanto`, `rs-ucan`, and `fil-forge/ucantone`?

## 2. Milestone Schedule ($28,000 USDC / 15 Weeks)

| Milestone | Timeline | Budget | Key Deliverables |
| :--- | :--- | :--- | :--- |
| **Milestone 1** | Weeks 1–5 | $9,000 USDC | EIP-712 & WebAuthn `varsig` specs, `@ucan-gate/varsig-codec`, JS/Rust/Go feasibility matrix, review-ready PRs to `ucan-wg/spec` |
| **Milestone 2** | Weeks 6–10 | $10,000 USDC | Review-ready PRs to `ucan-wg/receipt`, `@ucan-gate/receipt-verifier` (ledger + RPC verification), shared JSON/DAG-CBOR test vectors |
| **Milestone 3** | Weeks 11–15 | $9,000 USDC | Crash-aware off-chain authorization/execution service, reproducible Calibration MCP agent & CLI demo, threat model & docs |

> Note: Upstream PR acceptance depends on `ucan-wg` maintainers; the deliverable is review-ready specifications and reference implementations.

## 3. 12-Point Technical Readiness Checklist

1. Deterministic EIP-712 and WebAuthn signing/verification vectors for delegations and invocations.
2. Unambiguous mapping between typed data, canonical DAG-CBOR, `varsig` headers, and CID reconstruction.
3. Enforcement of credential binding, canonical low-S signatures, audience, expiry, and caveat attenuation.
4. Atomic invocation reservation and cumulative service-side budget enforcement under concurrent load.
5. Multi-worker replay rejection via shared `invocation_cid` uniqueness constraints.
6. Verification of deployed Calibration `FilecoinPayV1` ABI, caller permissions, and rail parameters before execution.
7. Zero agent access to wallet owner private keys or rail-management/operator privileges.
8. Cryptographic binding of invocation, delegation chain, executor ID, `txHash`, and outcome in receipts.
9. Independent RPC verification of tx status, contract address, canonical block depth, and decoded settlement logs.
10. Crash recovery via pre-broadcast `SIGNED` transaction persistence and same-transaction rebroadcast.
11. Explicit handling of revocation races, expiry, RPC disagreement, replacement transactions, and chain reorgs.
12. Reproducible Calibration demo, public documentation, and review-ready PRs to `ucan-wg/spec` and `ucan-wg/receipt`.
