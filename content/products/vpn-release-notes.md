## De-Centralised VPN — Release Notes

Version history, tunnel transport updates, performance enhancements, and fixes for the De-Centralised VPN.

---

<!-- release-start:2026-12-24 -->
## 2026-12-24 — De-Centralised VPN now includes a specification and design guide.

- **Clearer decisions:** A new specification and design guide helps people see what De-Centralised VPN offers so they can decide if it matches their privacy and connectivity needs.

The new specification and design guide gives customers a straightforward way to understand De-Centralised VPN and plan private connectivity with more confidence.
<!-- release-end:2026-12-24 -->

---

## v0.1.1

* **Adaptive Path Migration:** Seamless switchover between direct LAN/WAN UDP hole-punching and `TURNS` relay transport during mobile network changes.
* **Hardware Runner Auto-Discovery:** Integrated `/v1/system` runner health probes for faster tunnel re-attachment after host sleep or reboot.

---

## v0.1.0

* **Initial Peer-to-Peer Mesh Tunnel:** Encrypted point-to-point TCP/UDP transport between browser control planes, edge capture nodes, and GPU compute runners.
* **Zero-Gateway Routing:** Eliminated centralized VPN concentrators so high-bitrate video and tensor payloads travel strictly between verified peers.
