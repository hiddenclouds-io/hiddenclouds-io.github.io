## On-Demand Stream-Commerce — Release Notes

Version history, development milestones, storefront integrations, and known preview limitations for **On-Demand Stream-Commerce** (`Sun` plan tier `0011`).

---

<!-- release-start:2026-12-24 -->
## 2026-12-24 — On-Demand Stream-Commerce now includes a specification and design guide.

- **Clearer next steps:** Specification and design details are now available so businesses can review On-Demand Stream-Commerce before they plan sales through on-demand video.

The new specification and design guide helps customers understand On-Demand Stream-Commerce and picture how on-demand streams could support their selling plans.
<!-- release-end:2026-12-24 -->

---

<!-- release-start:2026-12-15 -->
## 2026-12-15 — On-Demand Stream-Commerce is now part of the HiddenClouds.io product lineup.

- **Easier to find:** On-Demand Stream-Commerce now appears in the product lineup, so customers can see this offering when exploring HiddenClouds.io.
- **Included in plan comparisons:** Subscription plan materials now list On-Demand Stream-Commerce, making it easier to consider when reviewing tiers.
- **Still in development:** The offering remains in development, so customers can follow its progress without treating it as fully launched.

On-Demand Stream-Commerce is now visible in the HiddenClouds.io lineup and in plan comparisons, while remaining in development for customers who want to follow it.
<!-- release-end:2026-12-15 -->

---

## v0.1.0-dev (In Development Preview)

* **Okaneda.com™ Storefront Bridge:** Initial onboarding support connecting **Okaneda.com™** merchant handles (`TURI` X.509 OID `1.30.20.8`) with live **Channels** and **Services** broadcasts.
* **In-Flight Visual SKU Pinning:** Experimental binding between real-time WebGPU / remote GPU object detection events and timed product callout overlays in **Flows**.
* **Hardware & Digital Asset Catalog Sync:** Direct SKU linking with the VLM **Hardware** benchmark storefront and X.509-bound **Crypto Licensing** entitlements.
* **Itemized Settlement Pipeline:** Automated order event ingestion into **Transactions** for real-time financial bookkeeping and payout reconciliation.

---

## Development Preview Notes & Limitations

| Area | Current Preview Status |
| :--- | :--- |
| **Plan Availability** | Mapped to the **Sun (`0011`)** tier; marked *In Development* (`reserved: true`) during closed merchant testing |
| **Checkout Webhooks** | Supports `x-hikari-key` authenticated callbacks over `/v1`; multi-currency tax split templates are in active development |
| **Latency Targets** | Sub-500 ms glass-to-glass interactivity over WebRTC/TURN; 1.5–2.5 s over low-latency RTMPS ingest |
