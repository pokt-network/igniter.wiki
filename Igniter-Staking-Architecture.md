# 📚 Architecture Evolution

This document tracks major architectural changes to the Igniter staking flow, including version history, reasoning behind each change, and impact on system components.

---

## 📌 Version History

| Version | Date     | Summary                                   | Status     |
|---------|----------|-------------------------------------------|------------|
| v1      | 2024     | Initial staking flow with providers       | Active     |
| v2      | 2025-07  | More robust flow, with support for stake self healing | In Dev     |

---

## 🔄 Change Log

### 🧱 v1 — Initial Architecture (2024 to June 2025)
- Users selected a provider and signed transactions via Soothe Wallet.
- Providers generated node wallet keys on-demand.
- Igniter requested metadata + keys and stored signed transactions.
- Temporal workflows in Middleman handled broadcast and verification.

### ✨ v2 — Modular Flow + UX Simplification (2025-07)
- Providers are now optional and can pre-register keys.
- Flow allows for self-service staking without needing real-time provider interaction.
- Broadcast flow improved to decouple signature and submission.
- Introduced cleaner separation of responsibilities between Middleman frontend, workflow engine, and external service providers.

---

## 🎯 Rationale for v2 Transition

| Challenge in v1                             | Change in v2                                      |
|---------------------------------------------|---------------------------------------------------|
| Tight dependency on provider availability   | Added support for pre-configured or imported keys |
| Signing flow could be error-prone for users | Improved handling of signature sessions           |
| Broadcast flow relied on coordination       | Fully delegated to workflow engine                |

**Goals of the transition:**
- Reduce operational overhead on providers.
- Improve reliability and simplicity of the UX.
- Support staging and batch registration of provider keys.
- Enable faster iteration and extendability.

---

## 🔍 Minor Revisions

### v2 Minor Updates _(ongoing)_
- TBD after initial rollout.

---
