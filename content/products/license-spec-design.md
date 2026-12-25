# Crypto Licensing — Spec & Design

**SKU:** `HC-PRD-LIC-003`  
**Plan Enum:** `Plan.UMBRELLA` (`$19.99 /month`)  
**API Scope:** `crypto`, `tenants` (`/v0`, `/v1`)

## 1. System Overview
Crypto Licensing provides X.509 certificate-bound entitlement management, multi-plan CSR verification, and self-hosted Bridge federation for organizations, independent professionals, and partner/reseller networks.

```text
[WASM newCSR + TTXCODE] ---> [Bridge ConfirmCSRTransaction (Stripe Read-Only Verify)] ---> [Signed X.509 License]
```

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Certificate Format** | X.509 v3 DER/PEM with Hiddenclouds Private Enterprise OIDs (`1.30.20.1`–`1.30.20.8`) |
| **Subject Extensions** | `TID`, `TNAME`, `TEMAIL`, `TROLE`, `TPLAN`, `TISSUERID`, `TPHONE`, `TURI`, `TMETADATA`, `TTXCODE` |
| **Entitlement Model** | Typed `lib.Plan` & `lib.Role` protobuf enums serialized into canonical pipe-delimited `TMETADATA` |
| **Settlement Binding** | Non-financial Stripe `PaymentIntent` (`pi_...`) or `PromotionCode` (`promo_...`) verified via `ConfirmCSRTransaction` |

## 3. Design & Lifecycle Operations
1. **Zero-PII CSR Settlement:** Clients generate an asymmetric keypair in WASM (`self.newCSR`), embedding canonical `Plan` names and the Stripe authorization code (`TTXCODE`). The server verifies settlement read-only before issuing the signed X.509 certificate.
2. **Dedicated Bridge Federation:** Licensees can bootstrap independent Bridge root keypairs (`bootstrap_bridge_keypairs`) and migrate tenant keypairs across Bridge deployments (`replace_keypair`).
3. **Live Registry Governance:** Administrators manage plan updates, role assignments, renewals, and revocations centrally through the License Registry (`admin:data:license:*`).