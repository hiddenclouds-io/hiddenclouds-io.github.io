## Private RTMP Service — Release Notes

Version history, ingest codec support, virtual monitor updates, and fixes for the Private RTMP Service.

---

## v0.1.1

* **Zero-Copy Bridge to In-flight Video Analytic:** Virtual monitor channels can now forward decoded frames directly into WebGPU and remote runner analytic pipelines.
* **Low-Latency `RTMPS` Handshake:** Reduced TLS ingest startup latency for hardware encoders and mobile **Cell™** broadcasters.

---

## v0.1.0

* **Authenticated Virtual Remote Monitors:** Initial release supporting encrypted `RTMPS` live ingest for screen shares, studio encoders, and industrial cameras.