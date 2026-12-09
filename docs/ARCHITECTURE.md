# Architecture & Sequence Flows

## 1. End-to-End System Flow

![System Architecture](diagrams/01-system-architecture.png)

## 2. Cryptographic Signing Flows

### A. Delegation with an EVM Wallet (EIP-712)

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Wallet Owner
    participant Wallet as EVM Wallet
    participant Codec as varsig-codec
    participant Agent as AI Agent (MCP)

    Owner->>Codec: Choose agent, capability, caveats, expiry
    Codec->>Codec: Build delegation payload & domain-separated EIP-712 typed data
    Codec->>Wallet: eth_signTypedData_v4 request
    Wallet->>Owner: Display human-readable fields
    Owner->>Wallet: Approve
    Wallet-->>Codec: secp256k1 signature
    Codec->>Codec: Encode varsig header + canonical DAG-CBOR + reconstruct CID
    Codec-->>Agent: Signed UCAN delegation (owner private key never shared)
    Note over Owner,Agent:  
```

### B. Delegation with a Passkey (WebAuthn)

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Wallet Owner
    participant Browser as Browser / Authenticator
    participant Codec as varsig-codec
    participant Agent as AI Agent (MCP)

    Owner->>Codec: Choose agent, capability, caveats, expiry
    Codec->>Codec: Build delegation payload + canonical challenge digest
    Codec->>Browser: navigator.credentials.get(challenge)
    Browser->>Owner: User presence / verification
    Owner->>Browser: Approve
    Browser-->>Codec: authenticatorData + clientDataJSON + P-256 signature
    Codec->>Codec: Verify challenge equality, origin, RP ID hash, UP/UV flags & low-S
    Codec->>Codec: Encode varsig header + canonical DAG-CBOR
    Codec-->>Agent: Signed UCAN delegation
    Note over Owner,Agent:  
```

## 3. Crash-Safe Execution & Recovery

![Transaction Lifecycle](diagrams/02-tx-lifecycle.png)

### A. Happy-Path Invocation & Execution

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
    Gate->>Gate: Verify signatures, audience, expiry, caveats & revocation
    Gate->>Store: Atomic reserve (invocation CID + service budget)
    Store-->>Gate: Reserved
    Gate->>Worker: Execute permitted operation
    Worker->>Worker: Build & sign raw tx
    Worker->>Store: Persist raw tx, sender, nonce, txHash (state: SIGNED)
    Worker->>Pay: Broadcast transaction
    Pay-->>Worker: Tx hash & canonical inclusion
    Worker->>Worker: Sign UCAN receipt (invocation CID + txHash + outcome)
    Worker->>Ledger: Append hash-linked receipt
    Worker-->>Agent: Receipt
    Note over Agent,Ledger:  
```

### B. Crash Recovery (No Duplicate Payments)

```mermaid
sequenceDiagram
    autonumber
    participant Worker as Execution Worker
    participant Store as Reservation Store
    participant RPC as Filecoin RPC
    participant Pay as FilecoinPayV1

    Worker->>Store: Persist signed raw tx (SIGNED)
    Worker->>RPC: Broadcast raw tx
    Note over Worker: Crash before saving RPC response
    Worker->>Store: On restart, load txs in SUBMITTING or SIGNED
    Worker->>RPC: Query txHash status
    alt Tx already known or mined
        RPC-->>Worker: Found
        Worker->>Store: Transition to CONFIRMED once depth reached
    else Tx unknown
        RPC-->>Worker: Not found
        Worker->>RPC: Rebroadcast SAME persisted raw tx (same nonce, same hash)
        RPC->>Pay: Executes at most once
    else RPC sources disagree
        Worker->>Store: Hold in UNCERTAIN_HOLD and keep budget reserved
    end
    Note over Worker,Pay:  
```

## 4. Independent Receipt Verification & Revocation Linearization

![Verification Pipeline](diagrams/03-verification-pipeline.png)

### A. Multi-RPC Audit & Reconciliation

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
    Note over Auditor,RPC2:  
```

### B. Revocation & Expiry Race Ordering

```mermaid
sequenceDiagram
    autonumber
    actor Owner as Wallet Owner
    participant Gate as Authorization Service
    participant Store as Reservation Store
    participant Worker as Execution Worker

    Owner->>Gate: Publish delegation revocation
    Gate->>Store: Record revocation (linearization point)
    par Concurrent invocation arrives
        Gate->>Store: Atomic reserve for new invocation
        alt Reserved before revocation recorded
            Store-->>Gate: Accepted (pre-revocation)
            Gate->>Worker: Proceed deterministically
        else Revocation already recorded
            Store-->>Gate: Rejected
            Gate-->>Gate: Return revoked error
        end
    end
    Note over Owner,Worker:  
```
