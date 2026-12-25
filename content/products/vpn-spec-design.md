# De-Centralised VPN — Spec & Design

**SKU:** `HC-PRD-VPN-002`  
**Plan Enum:** `Plan.LIGHTNING` (`$14.99 /month`)  
**API Scope:** `tenants`, `crypto` (`/v0`, `/v1`), `ops` (`/v1`)

## 1. System Overview
De-Centralised VPN establishes certificate-authenticated, peer-routed overlay tunnels across authorized tenant endpoints, cloud providers (AWS, Google Cloud, Microsoft Azure), and enterprise integrations (Salesforce CRM, SAP).

```text
[Tenant Endpoint A] <=== X.509 mTLS Signaling ===> [Bridge Coordinator]
         ^                                                  |
         +========== Direct Encrypted Peer Tunnel ==========> [Cloud / Service Runner B]
```

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Identity Anchor** | Local X.509 v3 certificate signed by Bridge CA (`TID: 1.30.20.1`, `TROLE: 1.30.20.4`) |
| **Tunnel Transport** | Mutual cryptographic challenge-response & encrypted peer-to-peer data plane |
| **TCP Port Forwarding** | Shadow-token authenticated forwarding (`tenant:tcp:forward:req:<token>`) |
| **Provider Connectors** | Amazon AWS, Google Cloud, Microsoft Azure, Salesforce (SFDC), Android, iOS |

## 3. Design & Security Architecture
1. **Local Private Key Custody:** Private keys remain strictly inside local browser storage or runner filesystems; peers authenticate directly against the Bridge CA chain.
2. **Decentralized Data Plane:** Once signaling completes via the Bridge, encrypted traffic routes directly between authorized peers without centralized VPN concentrator bottlenecks.
3. **Instant Serial Revocation:** Expiring or deleting a certificate serial number (`admin:data:license:expire:<serial_number>`) immediately terminates active overlay sessions and TCP forwards.