# Igniter Staking Flow (v2) - System Overview

> **🚧 Work in Progress**
>
> This document outlines the **v2 architecture** of the Igniter staking flow, introduced alongside the **Shannon protocol upgrade** (July 2025).
>
> For the legacy architecture, see 👉 [Igniter Staking Flow (v1)](./Igniter-Staking-Flow-(v1)).
>
> A detailed changelog and migration rationale is available in 👉 [Architecture Evolution](./Igniter-Staking-Architecture).

---

## 🎯 Purpose

The updated Igniter staking flow streamlines staking under Shannon, introduces stronger validation of on-chain state, and adds automated self-healing of key inconsistencies. It maintains support for user-controlled signing, while offloading verification, reconciliation, and status monitoring to background workflows.

---

## 🧩 Key Components

### 🔹 End User

- Interacts via the **Igniter Web DApp**.
- Signs transactions using the **Soothe Wallet Extension**.

### 🔹 Stake Igniter

- Web-based dapp coordinating:
  - Provider and service selection
  - Transaction creation and user signing
- Includes **workflow automation** for:
  - Executing signed transactions
  - Notifying providers

### 🔹 Provider

- Supplies node keys and service metadata.
- Exposes APIs to:
  - Generate or import keys
  - Configure node services and revenue share
  - Accept post-broadcast notifications from Igniter
- Runs background workflows to:
  - Track on-chain key state
  - Respond to inconsistencies
  - Monitoring key state and self-healing

### 🔹 RPC / REST

- Interface to the **Pocket Network** for:
  - Broadcasting transactions
  - Reading account and supplier status

### 🔹 Databases

- **Signed Transactions DB** (Igniter):
  - Stores signed txs (no private keys).
- **Key Store & Compliance DB** (Provider):
  - Stores generated keys
  - Tracks on-chain state
  - Logs detected compliance issues

---

## 🔄 End-to-End Flow

### 1. Staking Setup

- User opens the Igniter DApp.
- Selects:
  - Amount to stake
  - Owner address
  - Provider
  - Desired services (or uses defaults)
- Igniter requests suppliers from the Provider.

### 2. Provider Responds

- Provider:
  - Retrieves services
  - Generates new node keys
  - Configures services & output address
  - Stores key metadata
  - Returns information to Igniter

### 3. Transaction Preparation

- Igniter prepares the staking transaction using the received key & metadata.
- User signs via Soothe wallet.
- Signed transaction is stored.

### 4. Transaction Execution

- A periodic workflow:
  - Checks pending transactions
  - Executes them using the RPC interface
  - Uses RPC response code to determine success
- On success:
  - Provider is notified with:
    - Address, Tx Hash, and Status

---

## 🛡️ Key Compliance and Self-Healing

### ✅ Key Status Monitoring

- Provider runs periodic **Key Status Check** workflows that:
  - Query blockchain for current key/account state
  - Compare on-chain state vs. expected configuration
  - Store **Key Compliance Issues** when discrepancies are found:
    - Key not found
    - Owner mismatch
    - Insufficient stake
    - Wrong service configuration
    - Revenue share mismatch

### ⚠️ Key State Alerts

- Compliance issues are grouped and flagged.
- Alerts include conditions like:
  - `Owner Changed`
  - `Minimum Stake Dropped`
  - `Rev Share Incorrect`
  - `Services Not Found`

### ♻️ Self-Healing

- A **Key Reconciliation workflow** runs periodically to:
  - Read compliance issues
  - Attempt resolution per key:
    - Re-stake
    - Reconfigure services
    - Fix revenue share

---

## 📘 Differences from v1

| Feature                        | v1                                              | v2                                                   |
|--------------------------------|--------------------------------------------------|-----------------------------------------------------|
| Signature                      | Soothe (manual)                                 | Same                                                 |
| Verification                   | Delayed + polling                               | Immediate (sync RPC + result code)                   |
| Key Monitoring                 | N/A                                             | Periodic check against chain                         |
| Compliance Tracking            | N/A                                             | Logs issues when state diverges                      |
| Self-Healing                   | N/A                                             | Automated reconciliation workflows                   |
| Provider Notification          | One-off                                         | Notified post-broadcast                              |
| Service Selection              | Fixed per provider                              | Defaults + customizable                              |

---

## 📌 Diagram Reference

![image](https://github.com/user-attachments/assets/f45d59c6-02a8-4362-85a5-b4adb1cdb88d)

---

## ✅ Summary

This v2 architecture prepares Igniter for protocol-level changes introduced by Shannon, increases resilience, and shifts responsibility for stake consistency and healing to automated workflows in the provider. It continues to support user signature flow while minimizing coordination friction and ensuring long-term key integrity.
