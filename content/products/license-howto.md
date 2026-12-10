## Digital Licensing

Binds software seats, third-party integrations, and hardware entitlements directly to browser-generated X.509 certificates, keeping owner identity metadata local to your device while enabling zero-trust verification across bridges.

| Certificate Extension OID | Attribute Code | Purpose |
| :--- | :--- | :--- |
| `1.30.20.1` / `1.30.20.2` | `TID` / `TNAME` | Unique Tenant UUID and workspace display name |
| `1.30.20.4` / `1.30.20.5` | `TROLE` / `TPLAN` | Role authorization and subscribed tier entitlement |
| `1.30.20.6` / `1.30.20.8` | `TISSUERID` / `TURI` | Issuing bridge authority and canonical tenant URI |

---

## Step 1: Generate or Import a Device-Bound Certificate

1. Open **Settings → Certificate & Identity** to generate an X.509 keypair locally in WebCrypto or import an existing `.pem` / `.p12` bundle.
2. Submit a Certificate Signing Request (CSR) via `/v1/crypto` (`POST`) so the bridge signs your subscribed plan (`TPLAN`) and seat role (`TROLE`) extensions without ever receiving your private key.

---

## Step 2: Verify & Manage Seat Entitlements

1. Open **System Dashboard → Licenses** to inspect active seat allocations, expiration timestamps, and bound hardware runner fingerprints.
2. Export public verification certificates for offline or air-gapped edge runners so nodes can validate workspace entitlements locally.