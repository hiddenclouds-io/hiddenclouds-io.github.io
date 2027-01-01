# How-To Guide: Deploying HiddenClouds.io Load Balancing over TURN/STUN in Your Environment

This general guide walks you through preparing your environment, deploying the edge load balancer and backend services, adopting Load Balancing over TURN/STUN, and verifying live HTTPS and WebSocket traffic. Operators find Load Balancing over TURN/STUN in the HiddenClouds.io products listing, confirm it matches their TURN and STUN traffic, and verify a session completes without pinning an endpoint.

---

## 1. Environment Requirements

Before deploying, make sure your environment meets these basic prerequisites:

* **Compute Host(s):** Linux VM or bare-metal server (`x86_64` or `ARM64`) with **Docker** (Swarm mode supported) installed.
* **Network & Firewall Rules (Edge Node Only):**
  * **Inbound `TCP 80`:** Required for automatic Let's Encrypt certificate validation and HTTP-to-HTTPS redirection.
  * **Inbound `TCP 443`:** Required for public `https://` and `wss://` traffic.
  * **Backend Nodes:** Require **zero** public inbound ports when running on the same Swarm network or connecting outbound over TURN, STUN, or both.
* **DNS Records:** Point your domain's `A` (and optional `AAAA`) records—for example, `app.yourdomain.com`—to the public IP address of your Edge Node.
* **CI/CD Secret Store:** A GitHub repository (or equivalent CI runner) using encrypted **Environment Secrets** so credentials never sit in `.env` files on your servers.
* **Load Balancing over TURN/STUN:** In the HiddenClouds.io products listing, select Load Balancing over TURN/STUN. Check that the traffic you want balanced uses TURN relay, STUN discovery, or both, and use Load Balancing over TURN/STUN as the serving product for that traffic instead of directing clients to one fixed path. Confirm the specification, how-to guide, and release notes are available on the product page before you direct operators to the service.

---

## 2. Step-by-Step Deployment Workflow

### Step 1: Initialize Your Host Node
Bootstrap your VM with the HiddenClouds.io runner agent enabled for HTTP load balancing. During initialization, the host script automatically:
1. Initializes Docker Swarm and creates an encrypted private overlay network for internal traffic.
2. Prepares isolated directories for edge Let's Encrypt certificates (`acme-certs`), CA host identities (`certs`), and per-domain databases.
3. Launches container slots for the **Edge Proxy (`inout-pxy`)** and your **Domain Backends**, registering them cleanly with your CI runner pool without writing secrets to disk.

Verify your container services are active on the host:
```bash
docker stack services hc-http
```

---

### Step 2: Configure Your Domains & Secrets in GitHub
In your GitHub repository under **Settings → Environments**, configure your deployment variables and secrets:

1. **Variables (Non-Sensitive):**
   * `RPXY_ROUTES`: Comma-separated list of domains to load-balance (e.g., `app1.yourdomain.com,app2.yourdomain.com`).
   * `RPXY_ACME_EMAIL`: Notification email for Let's Encrypt SSL renewals.
   * `RPXY_ACME_PROD`: Set to `true` for live browser-trusted certificates (use `false` while testing DNS with Let's Encrypt Staging).
2. **Secrets (Encrypted):**
   * Add your HiddenClouds.io tenant `uid`, base64-encoded CA `metadata` key, registry token, and any optional third-party integration keys.

---

### Step 3: Start the Edge Load Balancer (`inout-pxy`)
Run the **Edge Proxy deployment job** (`ci-deploy-pxy`) from your GitHub Actions tab:
* **Target Runner Tag:** `["self-hosted", "inout-pxy"]`
* **Routes:** Confirm `RPXY_ROUTES` matches your DNS domains.

Once launched, the edge proxy immediately listens on ports `80` and `443`, provisions Let's Encrypt TLS certificates on demand, and redirects plain HTTP visitors to HTTPS.

---

### Step 4: Start Your Domain Backend Services (`http`)
Trigger the **Backend deployment job** (`ci-deploy-http`) for each domain you want to serve behind the load balancer:
* **Target Runner Tag:** `["self-hosted", "http", "<your-domain>"]`
* **Allowed Domains (`SAN_JSON`):** `'["<your-domain>"]'`

Each backend starts in **plain-HTTP internal mode** behind the edge proxy—skipping duplicate SSL checks while activating its CA-issued host identity and serving REST, WebSocket, and static/WebAssembly assets internally.

Traversal sessions that should share capacity across TURN and STUN paths belong on Load Balancing over TURN/STUN. Select and confirm the service, then complete **Adopt Load Balancing over TURN/STUN** so that traffic uses the service as the serving product instead of one fixed path.

---

## 3. Scaling & Adding Remote / NATed Hosts

* **Scaling Locally:** Increase the replica count for any domain service on your Swarm cluster to distribute concurrent streams across more CPU cores automatically.
* **Shared TURN and STUN capacity:** Check that the traffic you want balanced uses TURN relay, STUN discovery, or both. Identify the traversal sessions that should share capacity across TURN and STUN paths instead of staying pinned to one path. Use Load Balancing over TURN/STUN as the serving product for that traffic instead of directing clients to one fixed path.
* **Adding Cross-Network or Firewalled Hosts:** Spin up an `http` backend node in another cloud region, office network, or edge GPU device. Configure your STUN/TURN relay endpoints in the host's ICE catalog; the host traverses NAT automatically and joins the load-balancing pool without opening inbound firewall ports.

---

## 4. Quick Verification Checklist

Run these checks from any workstation to confirm your deployment is healthy:

1. **Check HTTP-to-HTTPS Redirection:**
   ```bash
   curl -I http://app1.yourdomain.com/robots.txt
   # Expected: HTTP/1.1 308 Permanent Redirect -> https://app1.yourdomain.com/robots.txt
   ```
2. **Verify Valid SSL Certificate & Backend Routing:**
   ```bash
   curl -I https://app1.yourdomain.com/robots.txt
   # Expected: HTTP/2 200 OK with valid Let's Encrypt certificate
   ```
3. **Verify Live WebSocket Upgrade:**
   Connect your client application (or `websocat`) to `wss://app1.yourdomain.com/v1/ws` to confirm full-duplex streaming through the proxy.
4. **Verify the session:** Complete a test TURN or STUN session through Load Balancing over TURN/STUN and confirm it succeeds without manual endpoint selection. The session completes without pinning an endpoint.
5. **Verify distribution:** After rollout, confirm new sessions are placed across available TURN and STUN paths and are not left on a single path.

### Quick Troubleshooting

| What You See | Likely Cause | How to Resolve |
| :--- | :--- | :--- |
| **`503 Service Unavailable`** | Domain is not listed in `RPXY_ROUTES`. | Add the domain to `RPXY_ROUTES` and re-run the edge proxy job. |
| **Redirected to corporate root URL** | Backend `SAN_JSON` does not include the domain name. | Add the domain to `SAN_JSON` in your backend deployment inputs. |
| **`502 Bad Gateway`** | Backend service is still starting up or stopped. | Check that the backend CI job is active for that domain. |
| **SSL certificate warning on first visit** | `RPXY_ACME_PROD` is set to `false` (Staging), or port `80` is blocked. | Open `TCP 80` & `443` on your firewall and set `RPXY_ACME_PROD=true`. |
| **Sessions remain on a single TURN or STUN path** | Traversal sessions stay pinned to one path, or clients still select an endpoint manually. | Confirm the traffic uses TURN relay, STUN discovery, or both, adopt Load Balancing over TURN/STUN as the serving product instead of one fixed path, and verify a test session succeeds without manual endpoint selection. |

---

## Adopt Load Balancing over TURN/STUN

Operators find Load Balancing over TURN/STUN in the HiddenClouds.io products listing, confirm it matches their TURN and STUN traffic, and verify a session completes without pinning an endpoint.

Select and confirm Load Balancing over TURN/STUN before you direct that traffic to the service.

1. **Open the product:** In the HiddenClouds.io products listing, select Load Balancing over TURN/STUN.
2. **Confirm protocol fit:** Check that the traffic you want balanced uses TURN relay, STUN discovery, or both.
3. **Adopt the service:** Use Load Balancing over TURN/STUN as the serving product for that traffic instead of directing clients to one fixed path.
4. **Verify the session:** Complete a test TURN or STUN session through the service and confirm it succeeds without manual endpoint selection.

After you adopt the service, confirm the specification, how-to guide, and release notes are available on the product page before you direct operators to the service. Identify traversal sessions that should share capacity across TURN and STUN paths instead of staying pinned to one path, and confirm new sessions are placed across available paths.
