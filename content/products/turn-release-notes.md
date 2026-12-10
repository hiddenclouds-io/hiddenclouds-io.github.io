## Enterprise TURN Service — Release Notes

Version history, relay protocol improvements, security patches, and operational updates for the Enterprise TURN Service.

---

## v0.1.1

* **TLS 1.3 `TURNS` Session Resumption:** Reduced handshake latency on `TCP/TLS 5349` fallback relays across symmetric enterprise firewalls.
* **Zero-Downtime Secret Rotation:** Added atomic credential rotation via `POST /v0/ice_services/reset` without dropping active DTLS-SRTP media allocations.
* **Multi-Region Candidate Prioritization:** Improved ICE candidate ordering to prefer lowest-RTT regional relay endpoints automatically.

---

## v0.1.0

* **Initial Managed STUN / TURN / TURNS Release:** Full `UDP 3478` and `TLS 5349` relay provisioning managed via `/v0/ice_services`.
* **Hikari Key Governance:** Authenticated CRUD lifecycle (`createIce`, `getIceList`, `updateIceById`, `deleteIceById`) integrated with workspace X.509 sessions.