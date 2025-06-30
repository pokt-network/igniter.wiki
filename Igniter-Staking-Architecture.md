# 📚 Architecture Evolution

This document tracks major architectural changes to the **Igniter staking flow**, including version history, reasoning behind each change, and the impact on system behavior and maintainability.

---

## 📌 Version History

| Version | Summary                                             | Status     |
|---------|-----------------------------------------------------|------------|
| v1      | Initial architecture: user-signed txs, async flow   | Active     |
| v2      | Shannon upgrade: compliance validation + self-healing | In Dev   |

---

## 🔄 Change Log

### 🧱 v1 — Initial Architecture (2024 to June 2025)
- Users initiated staking flows via Igniter.
- Transactions were signed manually using the **Soothe Wallet**.
- Igniter selected a provider and requested node keys and service configuration.
- Signed transactions were stored and broadcast asynchronously via background workflows.
- Verification was performed by polling the chain for confirmation.

### ✨ v2 — Shannon-Compatible Flow (July 2025)
- Introduced real-time sync verification using RPC response codes.
- Added **Key Status Check** workflows to track node consistency with expected on-chain state.
- Added **Key Compliance Issue** tracking to detect:
  - Incorrect owner address
  - Stake below minimum
  - Missing or misconfigured services
  - Revenue share mismatch
- Introduced **Key Reconciler** workflows that:
  - Periodically review compliance issues
  - Attempt automatic resolution (re-staking, service reconfiguration, etc.)
- Improved separation of responsibilities between Igniter and Providers:
  - Igniter: initiates and signs transactions
  - Provider: owns long-term health and state integrity of nodes

---

## 🎯 Rationale for v2 Transition

| Challenge in v1                                  | Solution in v2                                             |
|--------------------------------------------------|-------------------------------------------------------------|
| Manual verification of transaction success       | Sync RPC call with direct result code check                |
| No visibility into long-term node state          | Key Status Check workflows compare chain state vs expected |
| Errors like stake drop or config mismatch undetected | Compliance issues stored and reconciled                   |
| Manual debugging of provider issues              | Automated grouping, alerting, and healing workflows         |
| Difficult to ensure protocol consistency post-upgrade | Shannon-ready reconciliation and monitoring workflows      |

### Goals of the Transition
- Support new staking rules and behaviors introduced by Shannon.
  - Prepare for user selected services
  - Prepare for a world where users can no longer change services on their suppliers. See https://github.com/pokt-network/poktroll/pull/1524
- Improve system resilience by detecting and repairing inconsistencies automatically.
- Reduce operational overhead by shifting long-term consistency management to the provider.
- Enable alerting and observability into key life-cycle events and mis-configurations.

---

## 🔍 Minor Revisions

### v2 Minor Updates _(ongoing)_
- (Planned) Expose compliance issues to end users.
- (Planned) Introduce retry logic for reconciliation failures.
- (Planned) Add version tagging per service per provider.

---

## 🔗 Related Documents

- [Igniter Staking Flow (v1)](./Igniter-Staking-Flow-(v1))
- [Igniter Staking Flow (v2)](./Igniter-Staking-Flow-(v2))
