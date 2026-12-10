## Enterprise TURN Service

Enterprise TURN Service provides managed NAT traversal and media relay endpoints (`STUN` / `TURN` / `TURNS`) so peer-to-peer WebRTC video, audio, and data streams connect reliably across symmetric NATs and enterprise firewalls.

| Requirement | Expected Value |
| :--- | :--- |
| **Authentication Header** | `x-hikari-key` (generated from your local keypair) |
| **Signaling & Relay Ports** | `UDP 3478`, `TCP/TLS 5349`, UDP relay range `49152–65535` |
| **API Module** | `ice-services` (`/v0/ice_services`) |

---

## Step 1: Register a TURN Relay Service

Send a `POST /v0/ice_services` request (or execute `createIce` directly from **API Doc → v0.1.0 → ICE Services**) to register your relay URI and credentials:

```bash
curl -X POST 'https://api.hiddenclouds.io/v0/ice_services' \
  -H 'x-hikari-key: <YOUR_HIKARI_KEY>' \
  -H 'Content-Type: application/json' \
  -d '{
    "id": 1,
    "urls": "turns:turn.hiddenclouds.io:5349?transport=tcp",
    "username": "edge-relay-01",
    "credential": "<TURN_SHARED_SECRET>",
    "last_update": "2026-12-08T00:00:00Z"
  }'
```

---

## Step 2: Inspect & Rotate Relay Credentials

1. **List active relays:** Call `GET /v0/ice_services` to verify the registered `IceServiceList` payload returned to active streaming tenants.
2. **Rotate secrets in place:** Call `POST /v0/ice_services/reset` with updated credentials to rotate secrets without restarting your bridge coordinator.
3. **Update or remove an offer by ID:** Use `PUT /v0/ice_services/id/{id}` or `DELETE /v0/ice_services/id/{id}` when decommissioning regional relay nodes.

---

## Step 3: Verify WebRTC Relay Connectivity

1. Sign in to **System Dashboard → Tenants** and request a live stream from an active peer tenant.
2. Open **Dashboard → Bridge** (`Bridge Connectivity`) and confirm ICE candidate negotiation transitions to `connected` using a `relay` candidate.
3. Check **Dashboard → SysLog** to verify zero packet-drop warnings across the relay transport.