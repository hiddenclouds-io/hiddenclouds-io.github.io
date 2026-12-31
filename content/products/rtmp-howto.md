## Private RTMP Service

Attaches virtual remote monitors to your active compute and training services, ingesting live screen shares, camera feeds, and hardware encoder streams over authenticated RTMP / RTMPS channels.

| Parameter | Format / Value |
| :--- | :--- |
| **Ingest Endpoint** | `rtmps://rtmp.hiddenclouds.io:1936/live/<CHANNEL_UUID>` |
| **Stream Authentication** | Signed tenant stream challenge token (`/v0/crypto`) |
| **Supported Codecs** | `H.264 / AVC`, `H.265 / HEVC`, `AAC` audio |

---

## Step 1: Provision a Virtual Monitor Channel

1. Navigate to **System Dashboard → Channels / Services** and create a new **Private RTMP Virtual Monitor**.
2. Retrieve your channel UUID and temporary signed stream key generated via `/v0/crypto`.

---

## Step 2: Push from OBS, FFmpeg, or Hardware Encoders

Configure OBS Studio, a Teradek / industrial SDI encoder, or `ffmpeg` to publish directly to your authenticated `rtmps://` ingest URL:

```bash
ffmpeg -re -i input.mp4 \
  -c:v libx264 -preset veryfast -tune zerolatency \
  -c:a aac -f flv \
  "rtmps://rtmp.hiddenclouds.io:1936/live/<CHANNEL_UUID>?token=<STREAM_TOKEN>"
```

---

## Step 3: Bind to Live Preview or Edge Analytics

Open the virtual monitor card in **System Dashboard** to preview the low-latency stream or pipe frames directly into **In-flight Video Analytic**.