## Privacy Policy

**Effective Date:** January 1, 2026

Hiddenclouds Research<trademark> LLC ("Hiddenclouds", "we", "our", or "us") designs decentralized edge-computing, peer-to-peer media relay, and machine-perception software with local-first privacy architecture.

### 1. Local-First X.509 Identity & Key Custody

* **Browser-Generated Credentials:** Your cryptographic private keys and X.509 client identity certificates are generated locally inside your browser or edge runner and remain under your custody.
* **Zero Raw Specimen or Media Inspection:** Peer-to-peer WebRTC, DTLS/SRTP, and decentralized VPN payloads traverse managed TURN/relay endpoints as end-to-end encrypted ciphertext. Hiddenclouds does not inspect, record, or train models on customer media streams.

### 2. Information We Process

| Category | Examples | Purpose |
| :--- | :--- | :--- |
| **Account & Billing Metadata** | Organization name, notification email, phone number, selected `PLAN_CODE`, and Stripe payment tokens | Provisioning tenant entitlements, billing, and fraud prevention |
| **Relay & Session Telemetry** | TURN allocation timestamps, byte counters, ICE candidate transport type, and bridge heartbeat status | Enforcing plan quotas, diagnosing NAT traversal, and maintaining SLA uptime |
| **Cryptographic Public Identifiers** | X.509 certificate subject fingerprints and public keys | Zero-trust peer authentication and license seat verification |

### 3. Third-Party Processors

Payment card processing is handled directly by **Stripe, Inc.** Hiddenclouds does not store raw credit card numbers or CVV security codes on its infrastructure.

### 4. Data Retention & Deletion

Session telemetry logs rotate automatically within 30 days. You may revoke your X.509 identity certificate and request deletion of tenant contact records at any time through the System Dashboard or by contacting support.