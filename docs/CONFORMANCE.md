# Cross-Language Conformance & Feasibility Audit

## 1. Library Audit Matrix (Phase 0 Baseline)

Every cell below will be populated with tested commit/version evidence during Milestone 1 rather than assumed upfront.

| Capability | JS (`ucanto`) | Rust (`rs-ucan`) | Go (`fil-forge/ucantone`) |
| :--- | :--- | :--- | :--- |
| Canonical DAG-CBOR envelope | To audit | To audit | To audit |
| Varsig header handling | To audit | To audit | To audit |
| EIP-712 profile verification | To audit | To audit | To audit |
| WebAuthn profile verification | To audit | To audit | To audit |
| Receipt lifecycle structures | To audit | To audit | To audit |

* **Classification Categories:** Verified Native · Adapter-Backed · Requires New Implementation
* **Target Priority:** JavaScript/TypeScript and Rust are primary targets; Go (`fil-forge/ucantone`) is an interoperability stretch target.

## 2. Planned Conformance Fixture Suite (`/vectors`)

* **Valid & Invalid EIP-712 Vectors:** Delegations and invocations across chain IDs, domain mismatches, wrong signers, and non-canonical signatures.
* **Valid & Invalid WebAuthn Vectors:** Challenge digest mismatches, wrong origin or RP ID hash, missing UP/UV flags, and P-256 signature validation.
* **Caveat Attenuation Vectors:** Valid narrowing vs. invalid escalation of rail ID, asset, recipient, cumulative cap, or expiry.
* **Receipt & Reconciliation Vectors:** Confirmed settlement, reverted transaction, multi-attempt retry linkage, key rotation, and chain reorg invalidation.
