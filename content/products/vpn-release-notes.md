## De-Centralised VPN — Release Notes

Version history, tunnel transport updates, performance enhancements, and fixes for the De-Centralised VPN.

---

## v0.1.1

* **Adaptive Path Migration:** Seamless switchover between direct LAN/WAN UDP hole-punching and `TURNS` relay transport during mobile network changes.
* **Hardware Runner Auto-Discovery:** Integrated `/v1/system` runner health probes for faster tunnel re-attachment after host sleep or reboot.

---

## v0.1.0

* **Initial Peer-to-Peer Mesh Tunnel:** Encrypted point-to-point TCP/UDP transport between browser control planes, edge capture nodes, and GPU compute runners.
* **Zero-Gateway Routing:** Eliminated centralized VPN concentrators so high-bitrate video and tensor payloads travel strictly between verified peers.