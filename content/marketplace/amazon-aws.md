## Amazon AWS Cloud Runner & VPC Integration

Deploy Hiddenclouds GPU Service Runners directly onto Amazon EC2 (`g5`, `g6`, and `p4d` CUDA instances) and Amazon EKS clusters via AWS Marketplace, connecting cloud compute nodes to local browser workspaces over peer-to-peer encrypted tunnels without intermediate S3 media staging.

## Hybrid AWS Integration Architecture

| Integration Layer | AWS Resource / Hiddenclouds Service | Operational Role |
| :--- | :--- | :--- |
| **Compute Provisioning** | AWS Marketplace AMI / EKS + **Service Runner** | Launches pre-hardened NVIDIA CUDA runners inside private VPC subnets |
| **NAT & VPC Traversal** | AWS Security Groups + **Enterprise TURN Service** | Establishes sub-100ms WebRTC DTLS-SRTP media relays across private NAT Gateways |
| **Workload Tunneling** | VPC Private Subnets + **De-Centralised VPN** | Connects browser control planes directly to EC2 training nodes without public ingress IPs |
| **Entitlement Binding** | AWS IAM Instance Profile + **Digital Licensing** | Verifies runner identity against browser-local X.509 certificates |

## Reference Deployment Steps

1. **Launch the Hiddenclouds Runner AMI:** Subscribe to the Hiddenclouds Service Runner image in AWS Marketplace and launch a GPU-enabled EC2 instance (`g5.xlarge` or higher) inside a private VPC subnet with outbound UDP/TCP `443` enabled.
2. **Bind Your X.509 Workspace Token:** Open **System Dashboard**, generate a scoped runner CSR token under **Digital Licensing**, and pass the challenge hash via EC2 User Data or AWS Secrets Manager.
3. **Stream Live Feeds to EC2 CUDA Pipelines:** Attach a browser WebRTC feed or **Private RTMP Service** virtual monitor to **In-flight Video Analytic** so frames stream directly from edge capture devices into your VPC runner.

## Key Capabilities

* **Zero S3 Upload Bottlenecks:** Process live microscopy, industrial, or broadcast feeds in flight on EC2 GPUs without writing raw multi-gigabyte video objects to cloud buckets.
* **No Public Inbound Ports Required:** Outbound-only STUN/TURNS and **De-Centralised VPN** handshakes keep EC2 Security Groups locked down against public internet scans.
* **Spot & Auto-Scaling Resilience:** Ephemeral AWS Spot GPU runners register and detach dynamically via `/v1` Ops runner discovery endpoints.