## Zero-Trust Identity & Hardware-Bound Transport

Protect live media, control frames, and compute handshakes with browser-generated X.509 credentials, signed session attestation, and end-to-end encrypted relays.

---

## End-to-End Cryptographic Architecture

| Security Layer | Mechanism | Protection Scope |
| :--- | :--- | :--- |
| **Client Identity** | Browser-local X.509 keypair & custom tenant OIDs (`1.30.20.*`) | Eliminates server-side password databases and central private-key custody |
| **API & Runner Auth** | `x-hikari-key` challenge & `/v1/crypto` token hash verification | Signs every control-plane and runner registration request |
| **Media & Tunnel Transport** | WebRTC `DTLS-SRTP`, `TURNS`, and De-Centralised VPN | Encrypts video, audio, telemetry, and compute payloads end to end |

---

## Reference Implementation Example

1. **Generate Device-Bound X.509 Credentials:** Provision a self-signed or bridge-signed CSR certificate locally in the browser and bind tenant entitlements via **Digital Licensing**.
2. **Verify Stream Challenge Tokens:** Use `/v0/crypto` and `/v1/crypto` endpoints to validate peer session hashes before establishing media or runner channels.
3. **Enforce Encrypted Relay Paths:** Route traversal traffic through **Enterprise TURN Service** (`turns:` over TLS 5349) and **De-Centralised VPN** so intermediate relays never inspect plaintext payloads.

---

## Key Capabilities

* **Local Private-Key Custody:** Private keys are generated and stored on the user's endpoint rather than pooled in a central cloud vault.
* **Embedded X.509 Entitlements:** Encode role, plan, and tenant URI claims directly in certificate extensions for instant offline/edge verification.
* **Mutual Peer Attestation:** Verify both capture clients and GPU compute runners cryptographically prior to frame exchange.