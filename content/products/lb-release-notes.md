# Release Notes & Upgrade Readiness Guide

Use these release notes to track major platform milestones, evaluate new capabilities, and check whether your current environment requires configuration updates before upgrading.

---

<!-- release-start:2027-01-01 -->
## 2027-01-01 — HiddenClouds.io now lists Load Balancing over TURN/STUN in the product catalog.

- **Easier discovery:** Load Balancing over TURN/STUN appears in the HiddenClouds.io products listing, so teams can find the service directly.
- **Shared reference:** Specification, operating guidance, and release notes are published together so architects and operators use the same description of the service.
- **Balanced paths:** The service is offered so clients can rely on HiddenClouds.io to spread TURN and STUN traffic instead of pinning every session to one path.

Load Balancing over TURN/STUN is now a discoverable HiddenClouds.io product with published guidance. Customers can evaluate it as the service that balances TURN and STUN paths.
<!-- release-end:2027-01-01 -->

---

## Version 3.5.0 — *HikariTURN Edge & Cross-Network Release* (Current)
**Release Date:** January 2027  
**Upgrade Impact:** Moderate (Recommended upgrade for all multi-domain and streaming deployments)

### What's New for Subscribers
* **Dedicated Edge TLS & Load Balancing (`inout`):** Public SSL/TLS termination and Let's Encrypt certificate renewals are now handled centrally at the edge proxy. Backend services no longer compete for port `80` during certificate renewals, eliminating multi-replica rate-limit errors.
* **Cross-Network STUN/TURN Foundations:** Added native STUN UDP hole-punching and TURN relay transport support, preparing your cluster to pool backend hosts across separate cloud VPCs, CGNATs, and firewalled on-premise devices.
* **Unbuffered Real-Time Streaming:** Upgraded the proxy data plane for zero-buffer HTTP chunked streaming, instant WebSocket (`/v1/ws`) passthrough, and pre-compressed WebAssembly (`.wasm.br` / `.wasm.gz`) delivery.
* **Secret-Zero Deployment Pipeline:** Eliminated host `.env` file dependencies. Stack orchestration and credential delivery now run strictly in memory via GitHub Actions Environments.
* **Graceful Connection Draining & Usage Sync:** Backend nodes now drain active requests cleanly and flush API usage telemetry automatically during rolling restarts or scale-downs.

### Upgrade Checklist (From v3.4.x to v3.5.0)
Before upgrading an existing v3.4 deployment, review these three items so your cutover is seamless:
1. **Move Public Ports `80`/`443` to `inout-pxy`:** Public ingress ports now bind exclusively to the `inout-pxy` edge service rather than individual `http` backend containers. Re-running the v3.5 VM bootstrap script applies this layout automatically.
2. **Define Your Domain Allowlist (`RPXY_ROUTES` & `SAN_JSON`):** Set `RPXY_ROUTES` for the edge proxy job and `SAN_JSON` for each backend job in your GitHub Environment Variables so custom tenant domains route and pass CORS validation immediately.
3. **Standalone Compatibility Preserved:** If you operate a single standalone node without the `inout-pxy` load balancer, direct-TLS mode remains 100% backward-compatible—no application code changes required.

---

## Version 3.4.x — *Multi-Arch & Edge Compute Foundation*
**Status:** Supported (1 Minor Version Behind Current)

### Key Capabilities Included in v3.4
* Unified `x86_64` and `ARM64` (including `agentic` and DinD) container runtime images.
* Hardened static file confinement, malformed URL exploit pre-filtering, and automated scanner tarpitting (`SOFT_LIMIT` protection).
* Multi-vendor OAuth 2.0 dashboard callbacks and Brotli/Gzip WebAssembly asset negotiation.

> **Am I Too Far Behind on v3.4.x?**  
> **No.** v3.4.x shares the same core database schema and CA host identity keys (`uid` / `metadata`) as v3.5.0. Upgrading from v3.4.x to v3.5.0 is a **drop-in pipeline and container update** with zero data migration required.

---

## Version 3.3.x — *GPU / Jetson & Legacy Direct-Ingress Series*
**Status:** Maintenance Only (Upgrade Recommended)

### Key Capabilities Included in v3.3
* Dedicated NVIDIA CUDA (`x64.nvidia`) and Jetson (`arm64.jetson`) media/compute runner builds.
* Single-service direct HTTPS ingress (`github-runner-http`) with per-container TLS configuration.

> **Am I Too Far Behind on v3.3.x?**  
> **Plan a brief maintenance window.** While your CA identity keys carry forward unchanged, v3.3.x predates per-domain SQLite directory isolation and the split `inout-pxy` ingress layer. Before upgrading directly from v3.3.x to v3.5.0, back up your `~/.db/hikari.db` directory and update your host bootstrap script to the v3.5 stdin Swarm stack layout.