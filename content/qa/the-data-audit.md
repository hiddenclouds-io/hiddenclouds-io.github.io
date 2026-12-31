# The "Follow the Data" Audit: Hiddenclouds Research

![The 'Follow the Data' Audit: Hiddenclouds Research](https://youtu.be/27XhbK0ixlc)

Prospective subscribers evaluating Hiddenclouds Research™ face three practical questions before provisioning an account: how to register on a free tier without triggering unintended charges, where payment and financial details actually travel if a paid plan is selected, and whether the platform's architecture and legal policies back up its claims that it does not retain, use, or sell user data. Examining the portal's subscription components, server-bridge registration pipeline, Privacy Policy, and Terms of Use reveals a local-first cryptographic model—alongside specific telemetry retention windows and operational license clauses that every subscriber should understand.

---

## 1. How to Sign Up for a Free Subscription and Avoid Charges

Hiddenclouds Research™ structures its subscription catalog around six product-mapped tiers, two of which cost `$0.00 /month`. Because the registration wizard dynamically appends or omits the payment step based on your combined monthly total, avoiding charges depends on selecting only free-tier plans and verifying that your total remains `$0.00 /month` before completing the policy agreements.

| Plan | Product Mapping | SKU | `PLAN_CODE` | Monthly Rate | Availability |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Wind** | Enterprise TURN Service | `HC-PRD-TURN-001` | `0100` | `Free` (`$0.00 /month`) | Active |
| **Earth** | Private RTMP Service & VLM Portal Apps | `HC-PRD-RTMP-004` | `0001` | `Free` (`$0.00 /month`) | Active |
| **Lightning** | De-Centralised VPN | `HC-PRD-VPN-002` | `0101` | `$14.99 /month` | Active |
| **Moon** | In-flight Video Analytic (SIK + Managed VM) | `HC-PRD-ANL-005` | `0010` | `$14.99 /month` | Active |
| **Umbrella** | Digital / Crypto Licensing | `HC-PRD-LIC-003` | `0110` | `$19.99 /month` | Active |
| **Sun** | On-Demand Stream-Commerce | `HC-PRD-SCM-006` | `0011` | `$19.99 /month` | Reserved (*In Development*) |

### Step-by-Step Free Registration Workflow

To register without entering credit card details or incurring recurring fees, follow the portal's two-stage Sign Up flow:

1. **Compare and Select Only Free Tiers (`/sign-up/pricing`):** In the Plan Comparison view (`<corp-plans>`), select **Wind**, **Earth**, or both. Confirm that the summary bar displays `$0.00 /month` and that paid tiers (`Lightning`, `Moon`, `Umbrella`) are unselected. The **Sun** plan is reserved as *In Development* and cannot be selected.
2. **Verify Your Selection in Step 0 (`/sign-up/register`):** When you advance to the Registration Wizard (`<corp-signup>`), Step 0 (`Plan`) lists your itemized selection and combined **Total Subscription Pricing**. As long as only `Wind` and/or `Earth` are active, the total remains `$0.00 /month` and the progress bar displays only four steps (Steps `0` through `3`).
3. **Complete the Policy Agreements (Steps 1–3):** Step through **Privacy Policy** (Step 1), **Terms of Use** (Step 2), and **Disclaimer** (Step 3), clicking **I agree** after reviewing each document.
4. **Skip Card Entry Automatically:** Because the wizard only appends Step 4 (`Payment`) when `totalCents > 0`, selecting `$0.00 /month` plans suppresses the payment collection form (`#payment-form`) entirely. Clicking **I agree & Register** on Step 3 skips Stripe card charging—sending only a `$0` confirmation transaction to the server bridge (`bridge_pay`) to obtain a server transaction ID with no card details—and provisions your local X.509 tenant certificate directly.

### Important Billing and Free-Tier Caveats

While free tiers bypass billing, the **Terms of Use** establish two operational boundaries to keep in mind before upgrading or relying on free relays for production workloads:

* **As-Available Free Relay Limits:** Free-tier plans (explicitly noting `PLAN_CODE: 0100`) are provided on an as-available basis and may be rate-limited during peak relay contention.
* **Automatic Renewal on Paid Upgrades:** If you later bundle or switch to a paid tier (`Lightning`, `Moon`, or `Umbrella`), the Terms of Use specify that paid subscriptions renew automatically on a recurring billing cycle unless canceled prior to the renewal date.

---

## 2. Where Your Financial Data Goes

If you choose a paid subscription (`totalCents > 0`), the Registration Wizard dynamically appends **Step 4 (`Payment`)** after the Disclaimer. Tracing the data path from the browser form to the server bridge shows how card details are isolated from Hiddenclouds' application databases.

| Financial Data Element | Handling Mechanism | Stored on Hiddenclouds Servers? |
| :--- | :--- | :--- |
| **Raw Card Number & CVC** | Collected in `#payment-form` (or Stripe Elements `#payment-element`), transmitted for Stripe processing, and cleared from browser UI memory immediately after dispatch | **No** — Hiddenclouds' Privacy Policy states it does not store raw credit card numbers or CVV/CVC security codes |
| **Stripe Secret Key (`stp_pvk`)** | Isolated exclusively on the Go server bridge for executing and verifying Stripe API calls | Server-side secret only (never exposed to browser code) |
| **Payment Confirmation & Transaction ID** | Stripe returns a payment confirmation code (`pi_...`), and the server bridge issues a transaction record (`transaction.id`) | **Yes** — Used to verify payment against Stripe (`ConfirmCSRTransaction`) and bind the subscription |
| **Billing Contact & Plan Metadata** | Organization name, billing email, postal/ZIP code, selected `PLAN_CODE`s, and Stripe payment tokens | **Yes** — Processed for tenant entitlement provisioning, billing, and fraud prevention |

### How Payment Verification Connects to Your X.509 Certificate

Rather than tying billing to a traditional username-and-password profile, Hiddenclouds binds your payment confirmation to a cryptographic certificate through a three-part handshake:

1. **Direct Stripe Processing and Memory Clearing:** When you submit Step 4, the portal invokes `bridge_pay` to send the transaction and payment payload to the server bridge, immediately wiping the raw card number, expiration, and CVC from browser UI memory. On the server, `ProcessStripeTransaction` processes the charge through **Stripe, Inc.** using isolated server-side Stripe credentials and returns the Stripe confirmation code (`pi_...`) and server transaction record.
2. **Local Keypair and CSR Generation:** Your browser's WebAssembly (WASM) runtime generates an RSA private key locally on your device. Your private key never leaves your local Vault. Instead, the browser packages your selected pipe-delimited plan codes (`TMETADATA`), role, and payment transaction reference (`TTXCODE`, OID `2.5.4.999.10`) into a signed **Certificate Signing Request (CSR)**.
3. **Server Verification and Local Ledger:** The server bridge parses the CSR, verifies `TTXCODE` and the `TMETADATA` plan total directly against Stripe via `ConfirmCSRTransaction`, and returns a signed X.509 tenant certificate. Inside the authenticated dashboard, the **Transactions** module also provides a local WASM append-only ledger so you can mine and audit your own signed debit, credit, fee, invoice, and subscription records strictly with your local private key.

---

## 3. Auditing Hiddenclouds' Claims: Retention, Use, and Sale of Data

Hiddenclouds Research™ markets a privacy-by-architecture model, but a rigorous audit must distinguish between what is technically kept off-server, what is temporarily retained for operations, and what rights are granted in the legal terms.

| Data Category | Architectural / Policy Claim | Audit Verdict & Nuance |
| :--- | :--- | :--- |
| **Sale of Personal Data** | *"We do not sell your personal data."* (Privacy Policy) | **Confirmed in Policy:** Data is shared only with your consent or to comply with legal obligations, and exclusively with trusted partners upholding comparable protection standards. |
| **Private Keys & X.509 Subject Info** | Private keys stay in the local browser Vault; X.509 Subject fields (`CN`, `O`, `TID`, `TPLAN`) *"remain strictly local to your browser and are never retained on our systems for any purpose, including AI training."* | **Confirmed in Architecture & Policy:** Only the public key, CSR, and certificate fingerprints touch the server bridge. |
| **Media Streams & OAuth User Data** | WebRTC, DTLS/SRTP, and decentralized VPN payloads traverse TURN relays as end-to-end encrypted ciphertext; Google OAuth profile/calendar data is fetched directly in browser WASM without server storage. | **Confirmed in Architecture & Policy:** Hiddenclouds states it does not inspect, record, or train models on customer media streams. |
| **Account, Billing & Public Identifiers** | Organization name, notification email, phone number, `PLAN_CODE`, Stripe tokens, and X.509 public keys/fingerprints are processed. | **Retained for Operations:** Maintained for provisioning, billing, fraud prevention, and zero-trust seat verification until you revoke your certificate or request deletion. |
| **Relay & Session Telemetry** | TURN allocation timestamps, byte counters, ICE candidate transport types, and bridge heartbeat status are logged. | **Retained for 30 Days:** Session telemetry logs rotate automatically within **30 days** to enforce quotas, diagnose NAT traversal, and maintain SLA uptime. |
| **Submitted Content License** | Markdown Terms of Use states you retain all right, title, and interest in video feeds, datasets, model weights, and outputs; legacy JSON Terms of Use includes an operational license clause. | **Key Legal Nuance:** Legacy Terms of Use text grants Hiddenclouds a worldwide, non-exclusive, royalty-free license to use, reproduce, process, and display submitted content *"solely to operate and provide our services."* |

### Key Takeaways from the Audit

* **No Data Selling and No AI Training on Local/Encrypted Payloads:** Both the Privacy Policy and the X.509 Subject documentation explicitly rule out selling personal data or retaining local X.509 identity metadata for AI training. Media streams traverse relays as encrypted ciphertext, and third-party Google OAuth data is fetched directly into your browser's WASM memory rather than stored in a server database.
* **"Zero Retention" Does Not Mean Zero Telemetry:** Hiddenclouds does process and temporarily retain operational metadata—specifically billing/contact records, public X.509 identifiers, and **30-day rotating relay/session telemetry**—to run the network, enforce plan quotas, and prevent fraud.
* **Operational License Scope and Workload Boundaries:** While the Markdown Terms of Use emphasizes full user ownership of video feeds, datasets, model weights, and outputs, the legacy JSON Terms of Use includes a standard worldwide, non-exclusive, royalty-free license to process submitted content *solely to operate and provide the services*. Additionally, the **Disclaimer** notes that the platform is provided "as-is" and is not a certified medical device for primary clinical diagnosis. Prospective subscribers handling sensitive workloads should keep media peer-to-peer and encrypted end-to-end so relays only ever see ciphertext.

---

## 4. Practical Checklist for Prospective Subscribers

Before creating a tenant credential on the Hiddenclouds portal, prospective subscribers can verify their privacy and billing posture with four concrete checks:

1. **Confirm `$0.00 /month` Before Agreeing:** On `/sign-up/pricing` and Step 0 of `/sign-up/register`, verify that only **Wind** (`0100`) and/or **Earth** (`0001`) are selected and that Step 4 (`Payment`) does not appear in the progress bar.
2. **Back Up Your Local Keypair:** Because Hiddenclouds does not store your private key or maintain a central password database, export and securely back up your X.509 certificate keypair via **Settings → License Migration** (or **X.509 Subject**) once registered.
3. **Leave Optional X.509 Subject Fields Minimal:** Only populate optional identity OIDs (`Common Name`, `Organization Name`, etc.) if an authorized vendor requires verification; those fields stay local to your browser certificate.
4. **Exercise Deletion or Revocation Rights:** To remove tenant contact records or revoke a certificate at any time, use the **System Dashboard** or contact the Privacy Team at `info@hiddenclouds.io`.
