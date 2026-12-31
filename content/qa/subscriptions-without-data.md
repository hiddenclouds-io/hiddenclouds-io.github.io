# How Hiddenclouds Secures Subscriptions Without Your Personal Data

![How Hiddenclouds Secures Subscriptions Without Data](https://youtube.com/shorts/SaA4omMEQM4?feature=share)

## Privacy by Architecture, Not Just Policy

Most SaaS platforms require you to hand over an email address, password, billing profile, and personal metadata before you can even test a service—storing all of it in a central customer database.

Hiddenclouds Research™ takes a different approach. We separate **payment verification**, **cryptographic identity**, and **third-party integrations** between your browser and our server bridge so you can subscribe, activate plans, and connect external accounts without our servers storing your personal profile or private keys.

## How Subscription Activation Works

Whether you start on a **Free** tier (`Wind` or `Earth`) or bundle paid monthly tiers (`Lightning`, `Umbrella`, or `Moon`), activation happens in four steps without creating a traditional server-side user account:

1. **Select & Bundle Your Plans Locally**
   Choose one or more product tiers in the portal. Your draft selection and combined monthly total stay staged locally inside your browser session while you review our service agreements.
2. **Verify Payment Through Stripe (Paid Plans Only)**
   - **Free plans (`$0.00 /month`)** skip payment processing altogether—no credit card is requested.
   - **Paid plans** are processed directly through Stripe. Our server bridge verifies the charge using isolated server-side Stripe credentials and returns only a payment confirmation code—never storing your card numbers on Hiddenclouds infrastructure.
3. **Bind Your Subscription to a Local X.509 Keypair**
   Your browser's WebAssembly (WASM) runtime generates an RSA private key locally on your device. That private key stays locked in your local vault and is never transmitted to us. Instead, your browser sends a signed **Certificate Signing Request (CSR)** containing only your public key, selected plan codes, and payment confirmation reference.
4. **Receive Your Portable X.509 License Certificate**
   Our server verifies the CSR's payment reference against Stripe, signs your digital X.509 tenant certificate, and returns it to your browser. That certificate acts as your cryptographic subscription pass across Hiddenclouds relays, runners, and apps.

## What Stays on Your Device vs. What Touches Our Bridge

| Data & Credentials | Where It Lives | Stored on Hiddenclouds Servers? |
| :--- | :--- | :--- |
| **Private Key & Local Vault Passphrase** | Your browser / device only | No — generated and kept locally |
| **Optional Certificate Subject Info** | Embedded locally in your X.509 file | No — never retained or used for AI training |
| **Payment Card Details** | Handled directly by Stripe | No — only the Stripe confirmation ID is verified |
| **Signed X.509 Subscription Certificate** | Your browser & exported keypair backup | Verified cryptographically on connect |
| **Connected Google Profile & Calendar Data** | Fetched directly into your browser session | No — streamed straight from Google APIs to your browser |

## Connecting Google & Cloud Accounts Without Server Storage

If you choose to link an external account—such as Google for profile or calendar workflows—Hiddenclouds keeps your personal data off our servers while still protecting OAuth application secrets:

* **Protected Handshake:** Our server bridge holds only the OAuth application secret required to complete the initial authorization-code exchange with Google, so credentials are never exposed in public browser code.
* **Direct Browser-to-Google Access:** Once Google issues an access token for the permissions you approve, the token is handed back to your browser's local WASM runtime.
* **Zero Server Persistence:** Your browser fetches your profile or calendar events directly from Google's APIs in memory. Your emails, events, and profile details do not pass through a Hiddenclouds database.

## Common Questions Before You Subscribe

### Do I need a credit card to try a Free plan?
No. Selecting `Wind` (Enterprise TURN Service), `Earth` (Private RTMP & VLM Portal apps), or both at `$0.00 /month` bypasses billing completely and issues your X.509 tenant certificate right after you accept the policy agreements.

### Can I combine multiple product plans under one subscription?
Yes. You can bundle multiple active tiers in a single checkout, and all selected plan entitlements are cryptographically encoded into one X.509 certificate.

### How do I move my subscription to another computer or service runner?
Because there is no central username/password database, your X.509 certificate keypair *is* your portable account. Once signed in, you can export your certificate keypair from **Settings → License Migration** (or **X.509 Subject**) and import it onto another authorized browser, mobile app, or edge runner. Make sure to keep a backup of your exported keypair, as Hiddenclouds never holds a copy of your private key.

### Where can I review the full legal terms?
You can read our [Privacy Policy](/sign-up/privacy-policy), [Terms of Use](/sign-up/term-of-use), and [Disclaimer](/sign-up/disclaimer) at any time—both standalone in this documentation portal and step-by-step during registration.

[Explore Subscription Plans](/sign-up/pricing)