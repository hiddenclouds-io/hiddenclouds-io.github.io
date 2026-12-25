## De-Centralised VPN

Peer-to-peer encrypted TCP/UDP tunnels between your browser session, local edge devices, and remote GPU runners—without routing raw workload traffic through a centralized VPN gateway.

| Requirement | Expected Value |
| :--- | :--- |
| **Peer Identity** | Mutual X.509 certificate & tenant `TID` (`1.30.20.1`) |
| **Traversal Fallback** | Automatic STUN hole-punching with Enterprise TURN fallback |
| **Runner Discovery API** | `/v1/system` runner discovery & `/v1/crypto` token attestation |

---

## Step 1: Enroll Your Workstation or GPU Node

Launch the **Service Runner** daemon on your target workstation or private cloud VM so it registers its X.509 public fingerprint with your workspace bridge:

```bash
hc-runner tunnel up \
  --bridge https://api.hiddenclouds.io \
  --hikari-key "<YOUR_HIKARI_KEY>" \
  --expose tcp:8080,udp:9000
```

---

## Step 2: Establish a Peer-to-Peer Tunnel

1. Open **System Dashboard → Providers / Hardware** and locate the enrolled runner under your tenant namespace.
2. Click **Connect Tunnel** to complete mutual X.509 challenge verification and negotiate a direct encrypted UDP/TCP transport.
3. Route compute, database, or RTSP/RTMPS camera traffic directly over the bound local virtual endpoint without exposing public ingress ports.