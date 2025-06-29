# Igniter Staking Flow - System Overview

This document outlines the architecture and process flow for the **Igniter staking system**, which facilitates Pocket Network (POKT) staking by orchestrating interactions between users, providers, and the blockchain.

---

## 🎯 Purpose

Enable end users to easily stake POKT using a web dapp, with key provisioning and node configuration handled by Providers. The system coordinates the lifecycle of a transaction from preparation to on-chain verification.

---

## 🧩 Key Components

### 🔹 End User

* Interacts via the **StakeIgniter Web Dapp**.
* Signs transactions using the **Soothe Wallet Extension**.

### 🔹 Stake Igniter

* Web-based dapp used to:

  * Select amount and provider.
  * Orchestrate transaction creation.
  * Request keys and metadata from Providers.
* Includes a **Temporal Workflow Worker** that:

  * Periodically checks for pending transactions.
  * Broadcasts and verifies transactions via RPC.
* Stores signed transactions (without private keys).

### 🔹 Provider

* Offers node key generation and configuration services.
* Exposes API endpoints to:

  * Generate new wallet keys (node keys).
  * Include service metadata (e.g., per-service revenue share).
* Maintains its own **Temporal Workflow Worker** to support orchestration.
* Stores generated keys in a dedicated database.

### 🔹 RPC / REST

* Interface to the **Pocket Network** for:

  * Broadcasting transactions.
  * Querying transaction status.

### 🔹 Databases

* **Transactions DB** (Middleman):

  * Stores signed transactions and metadata.
* **Keys DB** (Provider):

  * Stores generated or imported node keys.

---

## 🔄 End-to-End Flow

### 1. Initiation

* User opens the Middleman dapp.
* Selects amount to stake.
* Chooses from a list of available providers.

### 2. Provider Interaction

* Middleman calls selected Provider:

  * Generates new node wallet keys.
  * Configures supplier metadata (services and revenue share).
  * Stores keys in the Provider's DB.
  * Returns keys and service info.

### 3. Transaction Preparation

* Middleman uses the supplied keys and metadata to prepare the staking transaction.
* Prompts user to sign transaction using the Soothe Wallet Extension.
* Signed transaction is stored in the Transactions DB.

### 4. Broadcast and Verification

* A **periodic Temporal workflow** in Middleman picks up pending transactions.
* Broadcasts transaction to the blockchain via RPC.
* Marks transaction as "verifying".
* Queries the blockchain after 1 block (\~30s).
* Once confirmed, marks transaction as verified.

---

## ⚙️ Provider Configuration

* Each Provider can:

  * Pre-configure supported services.
  * Assign revenue share percentages.
  * Manage node keys (currently new per request, but importable in the future).
* Providers operate independently, allowing the Middleman to support multiple providers.

---

## 🧠 Notes and Future Considerations

* Key generation is currently **non-deterministic** (new wallets).
* Future updates will allow **manual key management** by providers.
* System is designed for **asynchronous processing**, decoupling signature and broadcast phases.
* Transaction integrity and timing is maintained via **Temporal workflows**.

---

## 📌 Diagram Reference

![image](https://github.com/user-attachments/assets/d224d807-b3eb-4f69-8c00-3323a02cbcbd)

---

## ✅ Summary

This architecture allows staking of POKT to be modular, provider-extensible, and fault-tolerant through the use of workflows, signed transaction persistence, and periodic verification.
