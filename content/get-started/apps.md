## Step 2: Cell™ Apps (Android, iOS)

Pair native iOS, Android, and visionOS capture clients with your workspace to stream camera, audio, and spatial telemetry directly into real-time edge training pipelines.

---

## Pair a Mobile or Spatial Capture Client

1. Install **Hiddenclouds Cell™** on your Android or iOS capture device.
2. In **System Dashboard → Tenants**, generate a short-lived workspace pairing QR code or X.509 enrollment token.
3. Scan the token from the **Cell™** app to bind the device certificate to your tenant bridge over DTLS-SRTP.

---

## Configure Capture & Telemetry Streams

| Stream Channel | Transport Protocol | Edge Pipeline Usage |
| :--- | :--- | :--- |
| **Camera & Microphone** | WebRTC (`TURNS` fallback via Enterprise TURN) | Low-latency sub-100ms live preview and active inference |
| **6-DoF IMU & Spatial Pose** | WebRTC DataChannel / Protobuf | Synchronized frame-level pose and optical calibration metadata |
| **High-Bitrate Encoder Feed** | Authenticated `RTMPS` | Continuous virtual monitor ingest via Private RTMP Service |