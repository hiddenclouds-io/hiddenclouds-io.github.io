# In-flight Video Analytic — Spec & Design

**SKU:** `HC-PRD-ANL-005`  
**Plan Enum:** `Plan.MOON` (`$14.99 /month` · Provider Plan)  
**API Scope:** `compute` (`/v0`), `ops`, `callbacks` (`/v1`)

## 1. System Overview
In-flight Video Analytic (the **Provider Plan**) pairs in-browser WebGPU/WASM frame processors with a managed GPU virtual machine and Software Integration Kit (SIK) for real-time video perception, ROI frame extraction, and multimodal model training.

```text
[Live Video Feed] ---> [2D Canvas ROI Capture] ---> [Local Browser GPU | Remote Managed VM] ---> [Model JSON & Weights]
```

## 2. Technical Specifications
| Component | Specification |
| :--- | :--- |
| **Compute Topology** | Hybrid local browser GPU trainer + remote managed GPU VM runner |
| **Developer Tooling** | Software Integration Kit (SIK), CI/CD runner webhooks, remote terminal |
| **Prediction Messaging** | `tenant:data:prediction:setup:<prediction>`, `train:<prediction>`, `unset:<prediction>` |
| **Model Persistence** | Virtual filesystem (`/inori/model/json/<tid>`, `/inori/model/weight/<tid>`) & remote drives |

## 3. Design & Training Pipeline
1. **Live ROI Frame Selection:** Operators select bounding regions directly over active local or WebRTC video streams (`get_prediction_size`, `capture_frame_area`) without interrupting playback.
2. **Transparent Local/Remote Dispatch:** Training workloads execute locally via `configTrainer` / `procTrainer` or dispatch over peer messaging (`_peer_send`) to a remote GPU runner.
3. **Provider Service Monetization:** The included SIK and managed VM allow providers to package, integrate, and monetize custom AI perception workflows across the portal and Cell™ mobile apps.