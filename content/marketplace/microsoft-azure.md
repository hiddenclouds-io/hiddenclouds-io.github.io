## Microsoft Azure GPU Workspaces & Enterprise Network Integration

Connect Azure `NC`- and `ND`-series GPU virtual machines and Azure Kubernetes Service (AKS) clusters directly to Hiddenclouds workspaces, supporting strict corporate firewalls, ExpressRoute topologies, and X.509 hardware-backed seat governance.

## Azure Integration Architecture

| Integration Layer | Azure Resource / Hiddenclouds Service | Operational Role |
| :--- | :--- | :--- |
| **Accelerated Compute** | Azure Marketplace VM / AKS + **Service Runner** | Runs CUDA and ROCm vision-learning workloads inside Azure Virtual Networks (VNets) |
| **Enterprise Firewall Traversal** | Azure Firewall + **Enterprise TURN Service** | Relays TURNS (`TLS/443`) encrypted media streams across locked-down corporate proxies |
| **Peer-to-Peer Mesh** | Azure VNet + **De-Centralised VPN** | Bridges on-premises laboratory or factory hardware directly to Azure GPU subnets |
| **Identity & Seat Control** | Azure Key Vault + **Digital Licensing** | Enforces device-bound X.509 licensing alongside enterprise compliance boundaries |

## Reference Deployment Steps

1. **Provision via Azure Marketplace:** Deploy the Hiddenclouds Service Runner ARM/Bicep template onto an Azure `Standard_NC4as_T4_v3` (or higher) VM or AKS GPU node pool.
2. **Configure TURNS (`443`) Traversal:** Enable **Enterprise TURN Service** in your workspace so media and telemetry traverse strict Azure Firewall and corporate HTTPS inspection rules reliably.
3. **Attach Virtual Monitors & Edge Sensors:** Bind on-site encoders via **Private RTMP Service** or mobile capture nodes via **Cell™ Apps (Android, iOS)** to your Azure runner workspace.

## Key Capabilities

* **TURNS over Port 443 Compatibility:** Seamless media and data transport across symmetric NATs and restrictive enterprise egress policies.
* **Sovereign Data Handling:** Raw video streams move strictly peer-to-peer into customer-controlled Azure VNets without third-party SaaS storage intermediaries.
* **Unified Multi-Site Federation:** Link edge devices on factory or clinical floors to regional Azure GPU clusters within a single **System Dashboard** session.