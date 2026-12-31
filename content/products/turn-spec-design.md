# Enterprise TURN Service — Spec & Design

**SKU:** `HC-PRD-TURN-001`  
**Plan Enum:** `Plan.WIND` (`Free`)  
**API Scope:** `ice-services` (`/v0`), `system` (`/v1`)

## 1. System Overview
Enterprise TURN Service provides managed NAT traversal and encrypted WebRTC packet relay between browser GPUs, Cell™ mobile clients, and remote GPU training runners.

```text
[Browser / Cell Client] <== DTLS-SRTP / SCTP ==> [Hiddenclouds TURN Relay] <== WebRTC ==> [Remote GPU Runner]
          \_______________________ Bridge X.509 Session Token Signaling _______________________/
```

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Protocols** | STUN (RFC 5389), TURN (RFC 5766), TURN over TLS/DTLS (RFC 7350) |
| **Transports** | UDP, TCP, TLS 1.3 (`turns:`), DTLS 1.2+ |
| **Session Auth** | One-way symmetric token derived from local X.509 private key (`get_tkn`) |
| **Certificate OIDs** | `TID` (`1.30.20.1`), `TPLAN` (`1.30.20.5`) |
| **Data Plane** | End-to-end encrypted WebRTC `MediaStream` and `RTCDataChannel` payloads |

## 3. Design & Signaling Lifecycle
1. **Token Handshake:** Clients authenticate with the Bridge coordinator using a session token signed locally by their X.509 keypair.
2. **ICE Offer/Answer Exchange:** `create_offer`, `update_offer`, and `answer_offer` exchange SDP descriptions and ICE candidates over the Bridge message queue.
3. **Relay Failover:** When symmetric NATs or firewalls block direct peer connectivity, transport falls back automatically to `relay` allocations on TURN edge nodes.
4. **Zero Media Retention:** Relay nodes forward encrypted DTLS-SRTP frames strictly in memory without buffering or storing media payloads.