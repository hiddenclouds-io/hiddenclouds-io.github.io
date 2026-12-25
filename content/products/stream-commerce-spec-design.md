# On-Demand Stream-Commerce — Spec & Design

**SKU:** `HC-PRD-SCM-006`  
**Plan Enum:** `Plan.SUN` (`$19.99 /month` · *Reserved — In Development*)  
**API Scope:** `leads` (`/v0`), `sql`, `callbacks` (`/v1`)

## 1. System Overview
On-Demand Stream-Commerce enables hardware vendors and ML equipment manufacturers to demonstrate real-time training benchmarks on live streams while selling video-processing and machine-learning hardware directly inside the Hiddenclouds marketplace.

```text
[Live Benchmark Stream + Hardware Telemetry] ---> [Marketplace SKU Checkout] ---> [Stripe Settlement & Transaction Ledger]
```

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Availability** | Reserved (`statusLabel: "In Development"`, `reserved: true`) |
| **Target Ecosystem** | GPU/ASIC manufacturers, edge vision hardware builders, ML systems vendors |
| **Settlement Protocol** | Stripe Payment Element (`INIT_PMT`) + typed `lib.Transaction` / `lib.Product` protobuf ledger |
| **Accounting Sync** | Itemized portal `Transactions` bookkeeping & banking/fulfillment webhook callbacks |

## 3. Design & Storefront Flow
1. **Live Benchmark Verification:** Hardware vendors broadcast active training iterations paired with live telemetry metrics so buyers can compare real-world device specifications and throughput.
2. **In-Stream SKU Ordering:** Buyers initiate purchases directly from hardware catalog cards and live stream overlays without leaving the portal session.
3. **Zero-PII Transaction Bookkeeping:** Orders record strictly non-financial settlement authorization codes (`pi_...` / `promo_...`) and typed `Product` protobuf records inside the tenant `Transactions` ledger.