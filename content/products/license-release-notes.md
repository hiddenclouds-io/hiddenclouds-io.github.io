## Crypto Licensing — Release Notes

Version history, cryptographic X.509 entitlement updates, bridge verification changes, and fixes for **Crypto Licensing**.

---

<!-- release-start:2026-12-24 -->
## 2026-12-24 — Crypto Licensing now includes a specification and design guide.

- **Simpler planning:** Specification and design details are now available so organizations can review Crypto Licensing and see how it fits the products they want to license.

Customers can use the new specification and design guide to understand Crypto Licensing more quickly and make clearer choices about licensing their offerings.
<!-- release-end:2026-12-24 -->

---

<!-- release-start:2026-12-15 -->
## 2026-12-15 — HiddenClouds.io now presents its licensing offering as Crypto Licensing.

- **Clearer product name:** Licensing is now called Crypto Licensing, replacing the earlier Digital Licensing and x509 Licensing labels so it is easier to recognize.
- **Simpler plan review:** Crypto Licensing stays available when you compare and choose subscription tiers, so you can include licensing with the services you need.

Crypto Licensing gives customers a clearer name for HiddenClouds.io licensing when they review the offering and select a subscription.
<!-- release-end:2026-12-15 -->

---

## v0.1.1

* **Bridge CSR Signing & Hash Evaluation (`/v1/crypto`):** Added streamlined CSR attestation (`/v1/crypto/csr`) and symmetric token hash verification (`/v1/crypto/token`) endpoints.
* **Extended `1.30.20.*` Tenant OIDs:** Added `TPHONE` (`RFC 3966`) and `TURI` (`1.30.20.8`) subject extensions for federated multi-tenant and storefront verification.

---

## v0.1.0

* **Browser-Local X.509 Entitlement Engine:** Initial release of Crypto Licensing binding subscription plans and workspace seats directly to client-held X.509 certificates and stream challenge tokens (`/v0/crypto`).
