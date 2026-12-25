## ChatGPT Actions & Vision-Telemetry Assistant Integration

Connect ChatGPT Enterprise and custom GPT Actions to Hiddenclouds Collaboration API (`/v1`) endpoints to query structured **In-flight Video Analytic** telemetry, inspect runner status, and trigger edge workflows using natural language—without exposing raw video streams to external LLM servers.

## Privacy-Preserving LLM Architecture

| Integration Layer | Component / Hiddenclouds Service | Operational Role |
| :--- | :--- | :--- |
| **Structured Metadata Extraction** | **In-flight Video Analytic** | Converts live WebRTC and RTMP feeds into compact JSON anomaly and object events |
| **Authenticated Tool Calls** | OpenAI Actions + **Collaboration API (`/v1`)** | Executes scoped REST queries against `/v1` System, SQL, and Ops endpoints |
| **Cryptographic Authorization** | Hikari Auth Headers + **Digital Licensing** | Restricts ChatGPT Action requests to read/ops scopes authorized by your tenant token |
| **Media Isolation** | Peer-to-Peer WebRTC / **De-Centralised VPN** | Keeps raw optical and camera feeds local to your runners and browser workspace |

## Reference Implementation Steps

1. **Import the Collaboration API Schema:** Point your custom GPT Action or OpenAI tool configuration to `https://api.hiddenclouds.io/portal/api_v1.json` and select the required `/v1` System, SQL, and Ops operations.
2. **Configure Scoped Hikari Credentials:** Issue a least-privilege tenant challenge token via `/v1/crypto` so the assistant can query telemetry tables and runner health without full administrative privileges.
3. **Query Live Pipeline Events:** Prompt ChatGPT to summarize real-time detection counts, inspect runner availability, or schedule capture jobs while live video continues streaming peer-to-peer inside **System Dashboard**.

## Key Capabilities

* **Telemetry-Only LLM Context:** Share lightweight JSON bounding boxes, timestamps, and sensor readings with ChatGPT while proprietary video never leaves your private nodes.
* **OpenAPI-Native Onboarding:** Uses the exact same `api_v1.json` specification rendered inside **API Doc** for zero-drift schema integration.
* **Conversational Ops Automation:** Check bridge health, inspect runner queues, and query SQL telemetry summaries directly from ChatGPT threads.