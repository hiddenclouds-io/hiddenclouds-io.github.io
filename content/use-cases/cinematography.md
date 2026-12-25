## Real-Time Spatial Capture & Virtual Production

Synchronized camera, lens, and lighting telemetry streams directly to local and edge compute nodes for live look-dev, depth compositing, and multi-angle review.

---

## Distributed Virtual Production Architecture

| Stage | Transport / Service | Operational Role |
| :--- | :--- | :--- |
| **On-Set Camera Ingest** | Private RTMP / RTMPS Service | Captures SDI-to-RTMPS hardware encoder feeds onto virtual remote monitors |
| **Cross-Studio Review** | Enterprise TURN Service (WebRTC) | Relays low-latency 10-bit proxy and depth streams across symmetric studio NATs |
| **Live Previs & Keying** | In-flight Video Analytic | Executes real-time matte extraction, depth estimation, and LUT previewing |

---

## Reference Implementation Example

1. **Provision Virtual Stage Monitors:** Attach a **Private RTMP Service** endpoint to your active compute workspace and point your on-set Teradek or OBS hardware encoder to the authenticated RTMPS ingest URL.
2. **Connect Remote Colorists & Directors:** Share peer-to-peer WebRTC review channels backed by **Enterprise TURN Service** for sub-100ms transport across locked-down post-production firewalls.
3. **Run Live Depth & Framing Overlays:** Process incoming takes through **In-flight Video Analytic** to overlay real-time subject segmentation and exposure histograms during principal photography.

---

## Key Capabilities

* **Frame-Accurate Multi-Feed Sync:** Monitor A/B camera angles simultaneously without waiting for cloud proxy transcodes.
* **Encrypted Dailies Transport:** Keep unreleased footage strictly peer-to-peer between soundstage and editorial suites via DTLS-SRTP and decentralized VPN tunnels.
* **Device-Bound Review Seats:** Restrict external reviewer access to authorized X.509 browser certificates using **Digital Licensing**.