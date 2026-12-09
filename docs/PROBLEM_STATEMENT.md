# Problem Statement & Current System Study

## 1. Context: Autonomous Agents in Filecoin's Paid Storage Economy

As Filecoin expands paid on-chain storage and retrieval workflows through USDFC and the `FilecoinPayV1` EVM contract, autonomous AI agents are increasingly used to discover services, trigger rail settlements, and manage payment flows without continuous human intervention.

However, an AI agent cannot safely participate in an economic protocol unless its authority is cryptographically constrained, atomically enforced, and independently auditable outside the agent itself. Today, delegating Filecoin Pay actions forces wallet owners into unsafe compromises: sharing raw private keys, granting broad ERC-20 allowances, or approving full `FilecoinPayV1` operator permissions (which allow creating, modifying, terminating, or withdrawing from payment rails).

## 2. Baseline Assessment: What Already Exists vs. What Is Missing

UCAN (User Controlled Authorization Networks) already provides a strong foundation:
* `ucan-wg/spec` and `ucan-wg/invocation` (v1.0.0) define core capability attenuation, DAG-CBOR envelopes, nonces, and initial execution receipt concepts.
* `fil-forge/ucantone` provides a Go implementation covering canonical DAG-CBOR envelopes, `varsig` headers, and initial receipt structures.
* `ucan-wg/receipt` exists as an active working-group draft repository.

Despite these building blocks, three specific gaps prevent mainstream wallet and agent adoption (targeted by FIL-PGF RFP 3):

### Gap A: Wallet & Passkey Signing Interoperability (EIP-712 & WebAuthn `varsig`)
Mainstream EVM wallets (MetaMask, Rabby) sign structured EIP-712 typed data, while modern authenticators sign WebAuthn challenges (`P-256`). EIP-712 typed-data hashing and canonical DAG-CBOR UCAN signing are not automatically interchangeable. Without an unambiguous specification defining typed-data schemas for both delegations and invocations, `varsig` header identification, EVM address-to-DID profile binding, WebAuthn challenge/origin/RP ID checks, and rejection of noncanonical ECDSA signatures, standard wallets cannot natively issue UCANs.

### Gap B: Incomplete Receipt Lifecycle & Audit Boundaries (`ucan-wg/receipt`)
The UCAN Receipt specification (`ucan-wg/receipt`) leaves key operational semantics unresolved: multi-attempt execution linkage, failed or reverted transaction receipts, executor key rotation, chain reorganization handling, and complete receipt discovery per delegation. Furthermore, a signed UCAN Receipt is an executor's cryptographic attestation—not self-proving confirmation that a payment settled on-chain to the intended recipient.

### Gap C: Cross-Language Drift & Execution Concurrency Safety
Without shared JSON and DAG-CBOR conformance vectors tested across JavaScript (`ucanto`), Rust (`rs-ucan`), and Go (`fil-forge/ucantone`), implementations risk diverging on signature canonicality, caveat attenuation, and receipt verification. At the runtime layer, off-chain UCAN caveats alone do not prevent concurrent overspending across parallel agent invocations or duplicate payments caused by worker crashes between transaction broadcast and database persistence.

## 3. Explicit Scope & Trust-Boundary Discipline

UCAN-Gate intentionally separates what an off-chain authorization service can enforce from what the underlying EVM contract controls:
* **Off-Chain UCAN Verification:** In accordance with RFP 3, UCAN verification remains off-chain; this project does not introduce on-chain Solidity UCAN verifiers or store UCAN objects on-chain.
* **Service Policy vs. Contract Settlement:** An off-chain UCAN service can enforce atomic reservation and cumulative limits over the invocations it accepts, but it cannot impose a global on-chain ceiling if other permitted participants settle the same rail directly on `FilecoinPayV1`. UCAN-Gate documents this boundary explicitly and reconciles service-level receipt ledgers against canonical on-chain settlement logs.
