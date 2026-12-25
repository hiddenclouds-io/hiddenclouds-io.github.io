## Enterprise TURN Service — Release Notes

Version history, relay protocol improvements, security patches, and operational updates for the Enterprise TURN Service.

---

<!-- release-start:2026-12-24 -->
## 2026-12-24 — Enterprise TURN Service now includes a specification and design guide.

- **Easier to evaluate:** Specification and design details are now available so teams can review Enterprise TURN Service before they commit to a real-time connectivity plan.

Customers can now find specification and design information for Enterprise TURN Service in one place, making it simpler to judge fit and prepare dependable real-time connections.
<!-- release-end:2026-12-24 -->

---

## v0.1.1

* **TLS 1.3 `TURNS` Session Resumption:** Reduced handshake latency on `TCP/TLS 5349` fallback relays across symmetric enterprise firewalls.
* **Zero-Downtime Secret Rotation:** Added atomic credential rotation via `POST /v0/ice_services/reset` without dropping active DTLS-SRTP media allocations.
* **Multi-Region Candidate Prioritization:** Improved ICE candidate ordering to prefer lowest-RTT regional relay endpoints automatically.

---

## v0.1.0

* **Initial Managed STUN / TURN / TURNS Release:** Full `UDP 3478` and `TLS 5349` relay provisioning managed via `/v0/ice_services`.
* **Hikari Key Governance:** Authenticated CRUD lifecycle (`createIce`, `getIceList`, `updateIceById`, `deleteIceById`) integrated with workspace X.509 sessions.
