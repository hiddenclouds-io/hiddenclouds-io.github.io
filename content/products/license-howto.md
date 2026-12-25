## Crypto Licensing — How-To Guide

Crypto Licensing binds software seats, third-party integrations, and hardware entitlements directly to browser-generated **X.509 certificates** and symmetric token hashes, keeping owner identity metadata local to your device while enabling zero-trust verification across bridges.

| Setting Tab | Purpose |
| :--- | :--- |
| **Settings → X.509** | Embed optional owner and tenant OIDs (`CN`, `O`, `TID`, `TPLAN`) into your local certificate |
| **Settings → Token** | Derive a one-way symmetric cryptographic token hash from your local keypair |
| **Settings → Usage** | Inspect all applications, runners, and hardware assets bound to the active license |
| **Settings → License** | Export and migrate X.509 keypairs across bridge deployments |
| **Licenses → License Registry** | Track seat allocation, plan tier codes (`0001`–`0110`), and tenant status |

---

## Step 1: Generate or Request an X.509 Certificate

1. Open **System Dashboard → Settings → X.509** (`X.509 Subject`).
2. Populate your organization and tenant fields (`Common Name`, `Organization Name`, `Tenant ID`, `Subscribed Plan`). Your subject data stays strictly local in your browser and is never retained on Hiddenclouds servers.
3. For automated tenant provisioning or custom bridge SANs, call the `v1` Crypto endpoints:

```bash
curl -X POST '[https://api.hiddenclouds.io/v1/crypto/cer](https://api.hiddenclouds.io/v1/crypto/cer)' \
  -H 'x-hikari-key: <YOUR_HIKARI_KEY>'
```

---

## Step 2: Validate Cryptographic Token Hashes

Verify that a client's symmetric token hash matches its assigned certificate keypair before granting API or stream access:

```bash
curl -X POST '[https://api.hiddenclouds.io/v1/crypto/token](https://api.hiddenclouds.io/v1/crypto/token)' \
  -H 'x-hikari-key: <YOUR_HIKARI_KEY>'
```

---

## Step 3: Migrate a License to a New Bridge

1. In your source instance, open **Settings → X.509** or **Settings → Bridge** and export your X.509 certificate and private key archive.
2. Open **Settings → License** (`License Migration`) on the destination bridge instance.
3. Import the exported keypair files and confirm all bound assets appear under **Settings → Usage** and **Licenses → License Registry**.