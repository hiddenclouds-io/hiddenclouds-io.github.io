## In-flight Video Analytic — Release Notes

Version history, WebGPU and CUDA/ROCm pipeline improvements, model updates, and fixes for In-flight Video Analytic.

---

## v0.1.1

* **Hybrid WebGPU + Remote Runner Split Execution:** Added ROI pre-filtering in browser WebGPU prior to forwarding dense frames to remote CUDA/ROCm nodes.
* **MediaPipe & COCO-SSD Overlay Synchronization:** Improved sub-frame timestamp alignment between live video playback and bounding-box canvas overlays.

---

## v0.1.0

* **Initial Real-Time Stream Analytics Engine:** Unified live inference across WebRTC peer streams, local camera/screen capture, and Private RTMP virtual monitors.