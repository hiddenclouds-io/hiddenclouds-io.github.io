## Community Support, Technical Escalation & Enterprise Inquiries

Hiddenclouds Research™ combines open developer collaboration with direct engineering escalation paths for active subscribers, cloud marketplace tenants, and research collaborators. As part of our ongoing **community outreach effort**, we actively engage developers, edge-computing builders, and academic researchers in the open—triaging bug reports, sharing reference architectures, and shaping product roadmaps together on [GitHub Issues](https://github.com/hiddenclouds-io/hiddenclouds-io.github.io/issues).

Because tenant authentication relies on local-first X.509 certificates, please include your non-sensitive **Tenant Fingerprint** or **SKU Plan Tier** (never your private `.key` or `.pfx` file) when opening a direct support request, and omit any sensitive tenant identifiers when posting on public GitHub threads.

### Community Outreach & Open Collaboration

Our public issue tracker is a core pillar of the Hiddenclouds community outreach program—designed so troubleshooting knowledge, integration patterns, and feature discussions benefit the entire ecosystem rather than staying locked in private ticket queues:

* **Public Technical Q&A & Troubleshooting:** Search resolved threads or open an issue on [GitHub Issues](https://github.com/hiddenclouds-io/hiddenclouds-io.github.io/issues) for WebRTC/TURN setup, Service Runner deployment, WebGPU pipelines, and Collaboration API (`v0.1.0` / `v0.1.1`) usage.
* **Roadmap Feedback & Feature Requests:** Propose new marketplace connectors, Cell™ mobile workflows, and documentation improvements directly to the engineering and developer relations teams.
* **Research & Ecosystem Showcases:** Connect with fellow contributors working across biotech, cinematography, industrial AI, and spatial computing to co-develop reproducible edge-perception benchmarks.

### Support & Contact Channels

| Channel / Department | Contact Endpoint (Verify Alias) | Scope & Typical Inquiries |
| :--- | :--- | :--- |
| **Community Support & Outreach** | [GitHub Issues](https://github.com/hiddenclouds-io/hiddenclouds-io.github.io/issues) | Public developer Q&A, portal & documentation bug reports, feature requests, and open community collaboration |
| **Technical Support** | `support@hiddenclouds.io` | Private tenant troubleshooting, relay connectivity, Service Runner deployment, Cell™ apps, and API v0.1.1 escalations |
| **Enterprise & Licensing** | `sales@hiddenclouds.io` | Custom Umbrella/Moon volume seats, dedicated GPU runners, and AWS/GCP/Azure private offers |
| **Security & PKI Trust** | `security@hiddenclouds.io` | Private vulnerability disclosures, certificate revocation requests, and cryptographic audit inquiries *(do not post undisclosed vulnerabilities publicly)* |
| **Investor & Press Desk** | `ir@hiddenclouds.io` | Financial statement packets, accredited investor relations, media kits, and research briefings |
| **Careers & Talent** | `careers@hiddenclouds.io` | Engineering applications, research fellowships,community advocacy roles, and hardware vendor partnerships |

### Support Tiers & Target Response SLAs

| Subscription Tier | Covered Plans | Target Initial Response | Support Coverage |
| :--- | :--- | :--- | :--- |
| **Community & Starter** | Wind, Earth (Free) | 2–3 business days (community-triaged) | [GitHub Issues](https://github.com/hiddenclouds-io/hiddenclouds-io.github.io/issues) community support, documentation portal, [Get Started Guides](/get-started), and release notes |
| **Commercial Standard** | Lightning, Moon ($14.99 /mo) | Within 24 business hours | Direct email ticket escalation (`support@hiddenclouds.io`), GitHub issue prioritization, API integration guidance, and runner diagnostics |
| **Enterprise & Partner** | Umbrella ($19.99 /mo) & Custom SLA | Within 4–8 hours (Severity-1) | Priority engineering escalation, certificate lifecycle assistance, dedicated onboarding, and co-engineered community/partner integrations |

### Self-Service Diagnostics Checklist

Before opening a [GitHub Issue](https://github.com/hiddenclouds-io/hiddenclouds-io.github.io/issues) or submitting a direct technical ticket, running through these checks typically resolves common configuration issues immediately:

1. **Search Existing Community Threads:** Check open and closed [GitHub Issues](https://github.com/hiddenclouds-io/hiddenclouds-io.github.io/issues) for known workarounds, runner flags, and recent community advisories.
2. **Verify X.509 Certificate Validity:** Confirm your local client certificate is loaded in the [System Dashboard](/get-started/dashboard) and has not expired or been revoked.
3. **Check Control Plane Health:** Query the `System` health endpoints documented under [API v0.1.1](/products/api) against `https://api.hiddenclouds.io`.
4. **Review Product Release Notes:** Check recent protocol or runner configuration changes under [Products](/products) for your active SKU.