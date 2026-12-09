# UCAN-Gate

**Canonical EIP-712 / WebAuthn Varsig Profiles, UCAN Receipt Specification Finalization, and Verifiable Filecoin Pay Agent Execution**

> **Project Status:** Phase 0 — Ecosystem Research, Current System Study & Architecture Design (FIL-PGF R&D RFP 3 Proposal)  
> **Repository:** https://github.com/IIITM-Jay/ucan-gate  
> **License:** Dual MIT / Apache-2.0

## Overview

UCAN-Gate is an open-source protocol specification and reference implementation effort bridging User Controlled Authorization Networks (UCAN) with mainstream EVM wallets, WebAuthn Passkeys, and autonomous AI agent workflows on Filecoin.

Rather than granting AI agents raw wallet private keys or unrestricted ERC-20 / operator allowances, UCAN-Gate enables wallet owners to sign narrowly scoped, time-bound, budget-capped delegations for `FilecoinPayV1` operations, enforce atomic service-level spend and replay protection off-chain, and audit execution outcomes via finalized UCAN Receipts reconciled against canonical Filecoin RPC settlement records.

## Current Study Scope (Pre-Implementation Research)

This repository currently hosts our architecture study, threat model, and specification design covering:
1. **Upstream UCAN & Implementation Audit:** Reviewing `ucan-wg/spec`, `ucan-wg/invocation`, `ucan-wg/receipt`, `ucan-wg/go-varsig`, `ucanto` (JS), `rs-ucan` (Rust), and `fil-forge/ucantone` (Go) to separate existing verified primitives from open specification ambiguities.
2. **Filecoin Pay V1 Execution Semantics:** Auditing the deployed Calibration `FilecoinPayV1` EVM contract interface, rail parameters (`railId`, `untilEpoch`, lockups, rates), and caller restrictions prior to freezing capability schemas.
3. **Cryptographic & Concurrency Guarantees:** Reconciling EIP-712 typed-data hashing and WebAuthn challenge verification with canonical DAG-CBOR `varsig` envelopes, alongside a crash-aware execution state machine.

## Architecture & Trust Boundaries

```text
[Wallet Owner]
   │  EIP-712 Typed Data (secp256k1) OR WebAuthn Challenge Digest (P-256)
   ▼
[Canonical Varsig Codec] ──► Deterministic DAG-CBOR UCAN Delegation
   │
   ▼ (Attenuated Delegation Chain)
[AI Agent Runtime (MCP)] ──► Signed UCAN Invocation (Scoped Filecoin Pay Op)
   │
   ▼
══════════════════════ AUTHORIZATION TRUST BOUNDARY ══════════════════════
   │  1. Signature, DID/Credential, Audience, Expiry, Revocation, Caveats
   │  2. Atomic Reservation (Invocation CID Deduplication + Spend Cap)
   │  3. Pre-Broadcast Signed Tx Persistence (RESERVED -> SIGNED -> SUBMITTING)
   ▼
[Execution Worker] ──────► Submits Scoped Tx to FilecoinPayV1 (Calibration)
   │
   ▼
════════════════════════ EXECUTION TRUST BOUNDARY ════════════════════════
   │  4. Executor Signs UCAN Receipt (Attestation of Invocation + Tx Hash)
   │  5. Independent Verifier Audits Receipt Ledger + Canonical FEVM Logs
   ▼
[Verified Settlement]
