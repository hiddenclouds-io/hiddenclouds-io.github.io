## Zoom Custom RTMPS & Real-Time Video SDK Bridge

Ingest live Zoom Meetings, Zoom Webinars, and Zoom Video SDK feeds directly into Hiddenclouds **Private RTMP Service** virtual monitors and **In-flight Video Analytic** pipelines for real-time edge inference, spatial overlays, and sovereign session governance.

## Zoom Media Bridge Architecture

| Integration Layer | Zoom Feature / Hiddenclouds Service | Operational Role |
| :--- | :--- | :--- |
| **Live Stream Ingest** | Zoom Custom Live Streaming + **Private RTMP Service** | Routes authenticated RTMPS meeting/webinar feeds onto virtual remote monitors |
| **Real-Time Edge Vision** | Zoom Video Feed + **In-flight Video Analytic** | Applies live WebGPU, MediaPipe, and CUDA/ROCm analytics to active broadcasts |
| **Low-Latency Return Relay** | Zoom Video SDK + **Enterprise TURN Service** | Distributes processed commentary or annotated WebRTC sub-streams to reviewers |
| **Session Access Control** | Host Controls + **Digital Licensing** | Restricts virtual monitor viewing and analytic pipelines to X.509-verified seats |

## Reference Implementation Steps

1. **Provision a Private RTMPS Endpoint:** In **System Dashboard**, attach a **Private RTMP Service** virtual monitor to your active compute workspace to obtain a unique RTMPS Stream URL and Stream Key.
2. **Configure Zoom Custom Live Streaming:** In your Zoom Meeting or Webinar settings, enable **Custom Live Streaming Service** and paste the Hiddenclouds RTMPS ingest URL, stream key, and workspace page URL.
3. **Run In-Flight Analytics on the Live Feed:** Bind the virtual monitor channel to **In-flight Video Analytic** to perform real-time transcription framing, visual telemetry extraction, or domain-specific model inference.

## Key Capabilities

* **Encrypted RTMPS Direct Ingest:** Capture high-definition Zoom broadcasts directly into your private runner workspace without routing through public social streaming platforms.
* **Live Compute & Training Integration:** Feed live collaborative review sessions straight into CUDA or ROCm pipelines in real time.
* **Authorized Reviewer Isolation:** Protect confidential briefings and clinical or studio reviews with local X.509 certificate verification.