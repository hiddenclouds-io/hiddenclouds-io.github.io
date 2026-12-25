## In-flight Video Analytic

Processes live WebRTC, local camera/screen, and RTMP video frames in real time—combining local browser WebGPU pre-processing (MediaPipe Vision, TensorFlow.js / COCO-SSD) with remote CUDA and ROCm GPU training nodes.

| Execution Tier | Runtime Engine | Workload |
| :--- | :--- | :--- |
| **Tier 1: Browser Edge** | WebGPU / WebGL (`MediaPipe`, `TF.js`) | Zero-RTT ROI cropping, pose landmarks, and object pre-filtering |
| **Tier 2: Dedicated Runner** | Attached `CUDA` / `ROCm` Service Runner | Heavy custom vision models, fine-tuning, and embedding indexing |

---

## Step 1: Select a Live Video Source

1. Open **System Dashboard → Training / Flows** and select an active WebRTC peer feed, local device camera/screen share, or **Private RTMP** virtual monitor.
2. Enable **Tier 1 WebGPU Pre-Processing** to run client-side object detection, segmentation, or skeletal tracking directly in the browser.

---

## Step 2: Attach a Remote GPU Training / Inference Node

1. Select an online CUDA or ROCm **Service Runner** connected via **De-Centralised VPN**.
2. Deploy or fetch your compute script (`/v0/compute`) to process filtered sub-frame tensors in flight and overlay live telemetry onto the preview canvas.