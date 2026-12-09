# Security Model & Trust Boundaries

## 1. Threat Matrix

| Threat | Planned Mitigation | Current State |
| :--- | :--- | :--- |
| Agent compromise or prompt injection | Zero key access, narrow caveats, short expiry, service-side budget | Planned (M3) |
| Replay of a signed invocation | Shared `invocation_cid` uniqueness constraint across workers | Planned (M3) |
| Concurrent overspend of service budget | Atomic DB reservation; `UNCERTAIN_HOLD` retains reservation | Planned (M3) |
| Cross-domain signature confusion | EIP-712 domain separation (`chainId`, `verifyingContract`) + `varsig` ID | Design (Phase 0) |
| WebAuthn misuse or origin spoofing | Credential binding, exact challenge match, origin & RP ID hash, UP/UV flags | Design (Phase 0) |
| ECDSA signature malleability | Reject non-canonical (high-S) signatures | Design (Phase 0) |
| Worker crash between sign and broadcast | Persist raw signed tx before broadcast; rebroadcast only that exact tx | Planned (M3) |
| Lying or lagging Filecoin RPC | Multi-RPC cross-check, confirmation depth, explicit disagreement hold | Planned (M2–M3) |
| Chain reorganization | Finalize receipts only after confirmation depth; handle reorg state transitions | Planned (M2) |
| Receipt omission from ledger | Hash-linked append-only ledger + signed checkpoints reconciled vs chain logs | Planned (M2) |
| Revocation vs. execution race | Defined database linearization point re-checked before `SUBMITTING` | Design (Phase 0) |

## 2. Explicit Scope & Non-Guarantees

* **Off-Chain UCAN Verification Only:** Per FIL-PGF RFP 3, UCAN verification stays off-chain. No Solidity UCAN verifier or on-chain UCAN storage is introduced.
* **Service Cap vs. Contract Settlement:** An off-chain UCAN cap limits invocations accepted by the UCAN-Gate service; it cannot impose a trustless global ceiling if other permitted parties settle the same `FilecoinPayV1` rail directly on-chain. UCAN-Gate reconciles service receipts against canonical on-chain events to surface any discrepancy.
* **Receipts Are Attestations, Not Proofs:** A signed UCAN Receipt attests to what the executor observed; `@ucan-gate/receipt-verifier` independently validates settlement against canonical Filecoin RPC data.
* **Strict Agent Privilege Exclusion:** The agent is not given the wallet owner's private key, ERC-20 operator approval, or permissions to create, modify, re-rate, terminate, or withdraw from rails.
