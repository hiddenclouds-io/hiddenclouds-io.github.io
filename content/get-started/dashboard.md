## Step 1: System Dashboard

Initialize your browser-local X.509 identity, inspect bridge connectivity, and orchestrate live WebRTC and RTMP streaming sessions from the Vision-Learning Management (VLM) control plane.

[Launch System Dashboard](/products/dashboard)

---

## Workspace Prerequisites

| Component | Requirement | Notes |
| :--- | :--- | :--- |
| **Browser Engine** | Chromium 121+, Safari 17.4+, or Firefox 128+ | WebCrypto, WebRTC, and WebGPU enabled |
| **Identity Credential** | Local X.509 Certificate Keypair | Generated locally in browser storage; never uploaded |
| **Subscription Tier** | Earth (Free) or higher | Grants full Vision-Learning Management (VLM) portal access |

---

## Step 1: Generate Your Local X.509 Identity

1. Click **[Launch System Dashboard](/products/dashboard)** or navigate to **Settings → X.509** inside your authenticated workspace.
2. Populate optional subject fields (`CN`, `O`, `TEMAIL`, `TPLAN`) to identify your seat during peer or vendor verification.
3. Generate and export your `.pem` / `.p12` certificate keypair so you can back up or migrate your license across browsers and dedicated bridges.

---

## Step 2: Inspect Real-Time Telemetry Widgets

| Dashboard Panel | Verification Check | Expected State |
| :--- | :--- | :--- |
| **Bridge (`Dashboard → Bridge`)** | Verify WebSocket and STUN / TURN / TURNS signaling latency | `connected` (`host`, `srflx`, or `relay`) |
| **Streaming (`Dashboard → Streaming`)** | Track concurrent inbound/outbound WebRTC and RTMPS bitrates & WebGPU load | Live I/O metrics active |
| **Events & SysLog (`Dashboard → Events / SysLog`)** | Audit VLM operational logs, model checkpoints, and custom telemetry triggers | Streaming real-time events |

---

## Step 3: Launch an Interactive Session

1. Open **Tenants** in the left sidebar to inspect active peer connections and available capture feeds.
2. Select **Channels** or **VR** to attach a virtual remote monitor or 3D spatial canvas to any running service.
3. Enter your live workspace control plane below:

[Launch System Dashboard](/products/dashboard)