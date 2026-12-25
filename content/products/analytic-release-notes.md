## In-flight Video Analytic — Release Notes

Version history, WebGPU and CUDA/ROCm pipeline improvements, model updates, and fixes for In-flight Video Analytic.

---

<!-- release-start:2026-12-24 -->
## 2026-12-24 — In-flight Video Analytic now includes a specification and design guide.

- **Better preparation:** A new specification and design guide makes it easier to review what In-flight Video Analytic offers before teams put video insights to work.

Customers can consult the new specification and design guide to understand In-flight Video Analytic and plan video insight work with greater clarity.
<!-- release-end:2026-12-24 -->

---

## v0.1.1

* **Hybrid WebGPU + Remote Runner Split Execution:** Added ROI pre-filtering in browser WebGPU prior to forwarding dense frames to remote CUDA/ROCm nodes.
* **MediaPipe & COCO-SSD Overlay Synchronization:** Improved sub-frame timestamp alignment between live video playback and bounding-box canvas overlays.

---

## v0.1.0

* **Initial Real-Time Stream Analytics Engine:** Unified live inference across WebRTC peer streams, local camera/screen capture, and Private RTMP virtual monitors.
