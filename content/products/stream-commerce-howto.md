## On-Demand Stream-Commerce — How-To Guide

On-Demand Stream-Commerce (*In Development*) unites sub-second WebRTC/RTMPS video broadcasting, in-flight visual product recognition, and cryptographic checkout attestation—enabling merchants and hardware vendors on **Okaneda.com™** and custom storefronts to turn live streams into interactive shopping sessions.

| Architecture Layer | Hiddenclouds Module | Function |
| :--- | :--- | :--- |
| **Interactive Media Transport** | Enterprise TURN & Private RTMPS | Delivers low-latency multi-angle video and two-way buyer Q&A across firewalls |
| **Visual SKU Tagging** | In-flight Video Analytic (WebGPU / CUDA) | Detects showcased items in flight and pins timed SKU overlays to video frames |
| **Merchant Attestation & Ledger** | Crypto Licensing & Transactions | Signs checkout intents locally and records itemized settlements for accounting |

---

## Step 1: Provision a Shoppable Broadcast Channel

1. Authenticate into the **System Dashboard** and open **Channels** to allocate a dedicated RTMPS ingest slot, or use **Tenants** for sub-frame peer-to-peer WebRTC broadcasting.
2. Push your studio or mobile **Cell™ App** feed to your private channel:

```bash
ffmpeg -re -i studio_feed.mp4 \
  -c:v libx264 -preset veryfast -tune zerolatency -g 60 \
  -c:a aac -b:a 128k -ar 44100 \
  -f flv "rtmps://ingest.hiddenclouds.io/live/<COMMERCE_STREAM_KEY>"
```

3. Confirm stable frame ingestion and I/O throughput under **Dashboard → Streaming**.

---

## Step 2: Attach In-Flight Product Detection & SKU Overlays

1. Open **Services**, select your active broadcast processor, and attach an object/SKU detection pipeline (`COCO-SSD` or a custom model trained under **Training**).
2. Configure a rule in **Flows** mapping detected product classes or presenter cue events to your catalog SKUs (e.g., GPU hardware units from **Hardware** or storefronts on **Okaneda.com™**).
3. Preview synchronized product cards and 3D spatial asset inspection inside the stream preview modal or **VR** canvas.

---

## Step 3: Verify Signed Checkout Callbacks & Bookkeeping

1. Register inbound order webhooks or validate tenant session tokens via the `v1` Collaboration API:

```bash
curl -X POST '[https://api.hiddenclouds.io/v1/crypto/token](https://api.hiddenclouds.io/v1/crypto/token)' \
  -H 'x-hikari-key: <YOUR_HIKARI_KEY>'
```

2. Inspect real-time purchase conversion triggers in **Dashboard → Events**.
3. Open **Transactions** to audit itemized order lines, fee splits, and accounting exports linked to your banking integration.