# Technical Methodology & Acceptance Criteria

## 1. Cryptographic Signing Profiles (`varsig`)

UCAN-Gate specifies deterministic signing profiles for both UCAN delegations and invocations without conflating EIP-712 digests with DAG-CBOR hashes:

* **EIP-712 Profile (`secp256k1`):**
  * Defines explicit typed-data structs for delegations and invocations with domain separation (`name`, `version`, `chainId`, `verifyingContract`).
  * Specifies one unambiguous mapping from typed-data fields to canonical DAG-CBOR UCAN payloads, `varsig` header identification, signature verification, and deterministic CID reconstruction.
  * Defines EVM wallet address binding as an explicit profile extension rather than assuming `did:pkh` is a mandatory UCAN core DID method (where `did:key` is required).
* **WebAuthn Profile (`P-256` / `did:key`):**
  * Binds enrolled credential IDs and compressed P-256 public keys (`did:key`).
  * Derives the expected challenge from the canonical authorization digest and enforces exact equality against decoded `clientDataJSON.challenge`.
  * Validates `origin`, `rpIdHash`, User Presence (`UP`), and User Verification (`UV`) flags, and rejects noncanonical ECDSA signatures.

## 2. Filecoin Pay V1 Scoping & Execution State Machine

Before freezing capability schemas, the project validates the deployed Calibration `FilecoinPayV1` contract ABI, `settleRail` call parameters (`railId`, `untilEpoch`), and caller restrictions. The reference capability is restricted to settling a pre-existing, explicitly authorized rail—never authorizing operator approval, rail creation, rail modification, rate increases, rail termination, or fund withdrawal.

To reduce concurrent budget race conditions and broadcast crash windows, the off-chain receiving service runs a persistent transactional state machine:

```text
RESERVED ──► SIGNED ──► SUBMITTING ──► CONFIRMED ──► RECEIPT_ISSUED
   │            │           │
   ▼            ▼           ▼
REVOKED /   REJECTED_   UNCERTAIN_HOLD ──► REVERTED_CONFIRMED (or CONFIRMED)
 EXPIRED   PRE_BROADCAST
