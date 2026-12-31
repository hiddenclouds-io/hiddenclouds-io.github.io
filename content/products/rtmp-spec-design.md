# Private RTMP Service — Spec & Design

**SKU:** `HC-PRD-RTMP-004`  
**Plan Enum:** `Plan.EARTH` (`Free`)  
**API Scope:** `tenants`, `system` (`/v0`, `/v1`)

## 1. System Overview
Private RTMP Service attaches a virtual remote monitor and live RTMP ingestion channel to each active service, unifying broadcasts from desktop encoders, Android, iOS, and Apple visionOS inside the Vision-Learning Management (VLM) portal.

```text
[Encoder / Mobile / visionOS] == RTMP/RTMPS Ingest ==> [Service Channel] == Bridge Sync ==> [VLM Portal & 3D VR View]
```

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Ingestion Protocol** | RTMP / RTMPS live stream ingestion |
| **Channel Discovery** | `tenant:data:channels:list:req` -> `tenant:data:channels:list:<rtmp_channels>` |
| **Supported Platforms** | Web VLM Portal, Cell™ Android, Cell™ iOS, Apple visionOS |
| **Administrative Control** | Confirmed remote stream termination (`admin:data:service:status:<setting>`) |

## 3. Design & Channel Workflow
1. **Service-Attached Virtual Monitors:** Compute and training services expose dedicated RTMP ingestion endpoints for screen sharing, camera telemetry, and live model output inspection.
2. **Cross-Platform VLM Playback:** Tenants monitor concurrent streaming I/O and live feeds across web, mobile, and spatial computing clients.
3. **Deterministic Stream Cutoff:** Channel owners and administrators can terminate live ingestion immediately with round-trip confirmation events (`kill_channel`).