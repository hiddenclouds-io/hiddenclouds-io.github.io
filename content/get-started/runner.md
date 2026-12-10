## Step 3: Service Runner

Bootstrap dedicated CUDA, ROCm, or CPU compute runners on local workstations or cloud VMs and attach them to your bridge over peer-to-peer encrypted tunnels.

---

## Bootstrap an Edge Compute Runner

Register and launch a runner binary on any Linux, macOS, or Windows host equipped with NVIDIA CUDA, AMD ROCm, or multi-core CPU execution:

```bash
curl -fsSL https://api.hiddenclouds.io/portal/runner-install.sh | sh -s -- \
  --bridge https://api.hiddenclouds.io \
  --hikari-key "<YOUR_HIKARI_KEY>" \
  --accelerator cuda
```

---

## Attach Runner to Active Workflows

| Capability | Execution Mode | Operational Verification |
| :--- | :--- | :--- |
| **De-Centralised VPN Tunnel** | Peer-to-peer encrypted TCP/UDP | Runner appears under **Dashboard → Hardware / Providers** |
| **In-flight Video Analytic** | WebGPU pre-filter → CUDA / ROCm node | Sub-frame bounding boxes and embeddings stream back to live canvas |
| **Zero-Trust Isolation** | X.509 mutual attestation | Raw video frames never land on unencrypted intermediate storage |