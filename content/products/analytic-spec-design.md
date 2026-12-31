# Live Stream Analysis & Trainings — Spec & Design

**SKU:** `HC-PRD-ANL-005`  
**Plan Enum:** `Plan.MOON` (`$14.99 /month` · Provider Plan)  
**API Scope:** `compute` (`/v0`), `ops`, `callbacks` (`/v1`)

HiddenClouds.io specifies this product as Live Stream Analysis & Trainings, identified by SKU `HC-PRD-ANL-005`. The service is defined for analysis of live streams and for trainings associated with that analysis. Live Stream Analysis & Trainings is the canonical name used when the service is presented for selection.

---

## 1. System Overview
Live Stream Analysis & Trainings (the **Provider Plan**) pairs in-browser WebGPU/WASM frame processors with a managed GPU virtual machine and Software Integration Kit (SIK) for real-time video perception, ROI frame extraction, and multimodal model training. HiddenClouds.io defines the service for analysis of live streams and for trainings associated with that analysis.

```text
[Live Video Feed] ---> [2D Canvas ROI Capture] ---> [Local Browser GPU | Remote Managed VM] ---> [Model JSON & Weights]
```

---

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Service Identity** | Live Stream Analysis & Trainings, SKU `HC-PRD-ANL-005` |
| **Customer-Facing Name** | Live Stream Analysis & Trainings (canonical name presented for selection) |
| **Specified Purpose** | Analysis of live streams and trainings associated with that analysis |
| **Compute Topology** | Hybrid local browser GPU trainer + remote managed GPU VM runner |
| **Developer Tooling** | Software Integration Kit (SIK), CI/CD runner webhooks, remote terminal |
| **Prediction Messaging** | `tenant:data:prediction:setup:<prediction>`, `train:<prediction>`, `unset:<prediction>` |
| **Model Persistence** | Virtual filesystem (`/inori/model/json/<tid>`, `/inori/model/weight/<tid>`) & remote drives |

---

## 3. Design & Training Pipeline
1. **Live ROI Frame Selection:** Operators select bounding regions directly over active local or WebRTC video streams (`get_prediction_size`, `capture_frame_area`) without interrupting playback.
2. **Transparent Local/Remote Dispatch:** Training workloads execute locally via `configTrainer` / `procTrainer` or dispatch over peer messaging (`_peer_send`) to a remote GPU runner.
3. **Provider Service Monetization:** The included SIK and managed VM allow providers to package, integrate, and monetize custom AI perception workflows across the portal and Cell™ mobile apps.
4. **Service Selection:** Operators select the service by the specification name Live Stream Analysis & Trainings. That name is the identifier used when the service is presented for selection.

---

## 4. Service Identity & Selection
Live Stream Analysis & Trainings is the HiddenClouds.io specification name for live-stream analysis and related training. HiddenClouds.io identifies the product by SKU `HC-PRD-ANL-005`. The specified purpose is analysis of live streams and trainings associated with that analysis. Live Stream Analysis & Trainings is the canonical customer-facing name used when the service is presented for selection, and that name is the identifier operators use when selecting the service.
