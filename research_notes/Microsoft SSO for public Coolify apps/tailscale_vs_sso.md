# Tailscale (network layer) vs Microsoft Entra ID SSO (identity layer) for self-hosted Coolify apps

Research date: 2026-10-20. Pricing figures from third-party trackers are flagged as such. Nothing here names a real server or domain.

## 1. Tailscale security model, Entra ID as IdP, SCIM, Serve vs Funnel

### Takeaway
Tailscale hands authentication to an IdP (Microsoft/Entra ID is a built-in option), applies per-node ACLs/grants with optional device-posture conditions (including Intune compliance), and can require signed node admission (Tailnet Lock). Entra SCIM user/group sync is on Standard, Premium and Enterprise. Serve keeps a service tailnet-only and adds spoof-protected identity headers. Funnel makes a port fully public through Tailscale relays with no identity headers, which puts it in the same exposure class as any public endpoint.

### Cited Findings
**Identity and IdP**
- Tailscale does not handle identity itself. It delegates user authentication to native or custom OIDC providers. Microsoft (Microsoft Accounts, Office 365, Active Directory, Entra ID) is a built-in provider alongside Google, GitHub, Okta, OneLogin and Apple. The IdP is chosen when the domain is first activated, and only an Owner can set it — [Tailscale: Supported SSO identity providers](https://tailscale.com/docs/integrations/identity); [Tailscale identity](https://tailscale.com/docs/concepts/tailscale-identity)
- Custom OIDC needs a WebFinger endpoint as proof of domain ownership. The GA post tied it to plan tiers (free providers on Starter, enterprise IdPs on Premium/Enterprise, any provider for up to 3 users on Free). That post predates the 2026 plan rename, so the current tiering is unverified — [Tailscale blog: Custom OIDC GA](https://tailscale.com/blog/custom-oidc-ga)
- Owners can switch identity provider themselves from the admin console (changelog, Oct 14, 2026). Microsoft is supported as a target when the tailnet uses a custom domain. The tailnet's primary domain cannot change during a switch without Support — [Tailscale: Switch identity provider](https://tailscale.com/docs/integrations/identity/switch-identity-provider)

**SCIM with Entra ID**
- Entra ID user and group provisioning (SCIM) is on the Standard, Premium and Enterprise plans. It was Enterprise-only at first release — [Tailscale: User & group provisioning for Entra ID](https://tailscale.com/docs/integrations/identity/entra/entra-id-scim); [Tailscale blog: Entra ID provisioning](https://tailscale.com/blog/entra-id); the pricing page lists SCIM on "all paid plans" — [Tailscale pricing](https://tailscale.com/pricing)
- Setup steps:
  - In the Tailscale admin console (User management, Enable Provisioning), generate a SCIM key.
  - In Entra, add the Tailscale gallery app (it can be the same app as SSO) and open the Provisioning tab. Enter the Tenant URL and Secret Token, then run Test Connection. This needs at least the Cloud Application Administrator role.
  - Scope provisioning to assigned users and groups, or to all users with an attribute filter.

  — [Microsoft Learn: Tailscale provisioning tutorial](https://learn.microsoft.com/en-us/entra/identity/saas-apps/tailscale-provisioning-tutorial)
- Effects of Entra actions in Tailscale:
  - Disabling a user in Entra suspends them in Tailscale.
  - Deleting a user suspends them first, then deletes them after about 30 days.
  - Groups can be referenced in the policy file by name or by externalGroupId. A rename breaks name-based rules, which then fail closed.
  - If SSO and SCIM use separate apps, Tailscale recommends turning on user approval.

  — [Tailscale: Entra ID SCIM](https://tailscale.com/docs/integrations/identity/entra/entra-id-scim)

**ACLs/grants, device posture, Tailnet Lock**
- Posture conditions are named assertions about device attributes. They are attached to grants with `srcPosture`, and all conditions in one posture must match (AND logic). An unset attribute does not match, even under `!=`. Built-in attributes (`node:os`, `node:tsVersion`) are on every plan — [Tailscale: Postures in access rules](https://tailscale.com/docs/features/device-posture/postures-in-access-rules)
- The Intune integration (Standard, Premium, Enterprise) matches devices by serial number and syncs `intune:complianceState` and `intune:isEncrypted` as posture attributes. Other integrations: CrowdStrike, SentinelOne, Jamf, Kandji/Iru, Fleet, 1Password XAM, Huntress — [Tailscale: Intune](https://tailscale.com/docs/integrations/mdm/intune); [Enforce device compliance](https://tailscale.com/docs/use-cases/regulated-environment/enforce-device-compliance); [Posture integrations](https://tailscale.com/docs/features/device-posture/integrations)
- The pricing page puts basic posture on all plans and MDM/EDR integrations on paid plans. Just-in-time access is Premium and up — [Tailscale pricing](https://tailscale.com/pricing)
- Tailnet Lock: a new node's key must be signed by a trusted Tailnet Lock key before peers accept it. This removes the need to trust Tailscale's coordination server for node admission after first use (TOFU). Disablement secrets are shown only once, at `init`. The docs say it is available on "Personal and Enterprise" plans; whether Standard and Premium have it is unclear — [Tailscale: Tailnet Lock](https://tailscale.com/docs/features/tailnet-lock); [Tailnet Lock blog](https://tailscale.com/blog/tailnet-lock)

**Serve vs Funnel**
- Serve shares a local port, file or directory only with tailnet devices. It issues a `device.tailnet.ts.net` HTTPS certificate automatically, and ACLs still apply — [Tailscale: Serve](https://tailscale.com/kb/1312/serve)
- Serve adds the headers `Tailscale-User-Login`, `Tailscale-User-Name` and `Tailscale-User-Profile-Pic`, and strips any incoming copies to prevent spoofing. A client that reaches the backend directly can still forge them, so the backend should listen only on localhost. The headers are absent for tagged devices and for Funnel traffic. From v1.92, `--accept-app-caps` can forward app capabilities in a `Tailscale-App-Capabilities` header — [Tailscale: Serve](https://tailscale.com/kb/1312/serve)
- How Funnel works:
  - Public DNS points to a Funnel relay, which TCP-proxies over Tailscale to the device. The device's IP is not exposed.
  - TLS terminates on the device, and the relay cannot decrypt traffic.
  - Ports are limited to 443, 8443 and 10000, and names to `*.ts.net`. Custom domains are not supported.
  - Bandwidth limits apply and cannot be configured. Funnel is still labelled beta.
  - It needs the `funnel` nodeAttr, and the CLI's default grant is `autogroup:member`.
  - A port cannot be used by Serve and Funnel at once. Whichever command set the port last wins, so a stray `funnel` makes it "completely public."

  — [Tailscale: Funnel](https://tailscale.com/kb/1223/funnel)
- Funnel has been abused for phishing: TS-2024-012 records a Facebook phishing page hosted on Funnel — [Tailscale security bulletins](https://tailscale.com/security-bulletins)

### Inferences
- With Entra as the Tailscale IdP, Entra Conditional Access (MFA, compliant device) applies at Tailscale login, because login is an Entra sign-in to the Tailscale enterprise app. Tailscale postures then add continuous, per-connection device checks that a web-SSO-only setup does not have. I found no Tailscale doc explicitly describing Conditional Access, so this rests on standard Entra behaviour.
- Funnel is not a middle ground. It is public exposure with no identity, so anything funnelled needs app-level auth or SSO in front of it.
- Serve identity headers let an internal tool trust the user's identity without running its own SSO, as long as the backend binds to localhost.

### Gaps
- WireGuard and the "no inbound ports / NAT traversal via DERP" design were not fetched from a primary page in this session. They are well-established (see Tailscale's "How Tailscale works") but uncited here.
- Tailnet Lock availability on Standard and Premium is unclear from the docs fetched.
- Current custom-OIDC plan tiering after the 2026 rename is unverified.

## 2. Zero-trust framing: is "public but identity-aware" as safe as VPN?

### Takeaway
NIST SP 800-207 and BeyondCorp both reject network location as a basis for trust, and BeyondCorp explicitly puts every internal app behind an internet-facing access proxy instead of a VPN. NIST's model has two variants:
- **Agent/gateway (Tailscale-like):** gives more device visibility and hides resources from scanning.
- **Resource portal (SSO proxy-like):** needs no client, but NIST says outright that the portal can be discovered, attacked and DoS'd.

Neither is categorically "safer". The trade is a pre-auth attack surface (portal) against client burden plus control-plane trust (agent).

### Cited Findings
- NIST SP 800-207 states that zero trust assumes no implicit trust based solely on physical or network location (LAN vs internet). Tenet 2: all communication is secured regardless of network location. Section 2.2: the enterprise private network is not an implicit trust zone — [NIST SP 800-207](https://doi.org/10.6028/NIST.SP.800-207)
- NIST's perimeter critique: once attackers breach the perimeter, lateral movement is unhindered. ZTA is meant to "limit internal lateral movement" — [NIST SP 800-207](https://doi.org/10.6028/NIST.SP.800-207), Section 1
- NIST §3.2.3, Resource Portal-Based Deployment:
  - Benefits: no client software is needed, and it suits BYOD and inter-organisational collaboration.
  - Visibility drawback: the enterprise can only scan and analyse devices when they connect, so they "may be invisible to the enterprise between these sessions."
  - Exposure drawback: the model lets attackers discover and try to access the portal, or DoS it, so the portal must be well-provisioned.

  — [NIST SP 800-207](https://doi.org/10.6028/NIST.SP.800-207), §3.2.3
- NIST network requirement 4: enterprise resources should not be reachable without going through a PEP and should not accept arbitrary inbound internet connections. They "may not even be discoverable," which prevents scanning and DoS. NIST also notes that not every resource can be hidden this way — [NIST SP 800-207](https://doi.org/10.6028/NIST.SP.800-207), §2.2
- NIST threats:
  - §5.1, subversion of the PE/PA: a misconfigured or compromised policy administrator grants unapproved access. Changes must be logged and audited.
  - §5.2, DoS against the PEP or PA. NIST notes this risk "is also possible in legacy remote-access VPNs and is not unique to ZTA."
  - §5.3: ZT forces attackers to compromise an existing account or device, so accounts with broad policies become the main targets.

  — [NIST SP 800-207](https://doi.org/10.6028/NIST.SP.800-207), §5
- BeyondCorp: Google dropped the privileged corporate network. Access depends only on device and user credentials, regardless of network, with no traditional VPN. All enterprise apps sit behind an internet-facing access proxy that provides encryption, access-control checks and DoS protection, and they are registered in public DNS as CNAMEs to the proxy — [BeyondCorp: A New Approach to Enterprise Security (USENIX ;login:, 2014)](https://research.google.com/pubs/archive/43231.pdf)
- BeyondCorp Part III describes a centralised Access Proxy for coarse-grained policy. The same codebase also runs an SSH gateway — [BeyondCorp Part III: The Access Proxy](https://research.google/pubs/beyondcorp-the-access-proxy/); [PDF](https://research.google.com/pubs/archive/45728.pdf)
- BeyondCorp also depends on device inventory and trust tiers: managed devices, not just user SSO — [BeyondCorp 2014](https://research.google.com/pubs/archive/43231.pdf)

Argument for "VPN/overlay first": pre-auth endpoints get exploited.
- Classic SSL-VPN appliances are themselves internet-facing pre-auth targets, and exploitation continued through 2026:
  - Fortinet authentication bypass CVE-2026-24858 was exploited, per a CISA alert of Jan 28, 2026 — [CISA](https://www.cisa.gov/news-events/alerts/2026/01/28/fortinet-releases-guidance-address-ongoing-exploitation-authentication-bypass-vulnerability-cve-2026)
  - CISA issued a new alert for an exploited Ivanti Connect Secure flaw on Oct 13, 2026 — [CISA](https://www.cisa.gov/news-events/alerts/2026/10/13/cisa-urges-patching-newly-exploited-vulnerability-ivanti-connect-secure)
  - Secondary reports give the Ivanti flaw's ID as "CVE-2026-104935". That identifier looks anomalous, so verify it against the CISA page before quoting it.
- Verizon's 2026 DBIR reportedly shows vulnerability exploitation overtaking stolen credentials as the top initial access vector, with edge devices and VPNs at 22% of exploitation breaches. This comes via a vendor blog and was not checked against the DBIR — [Protectimus (secondary)](https://www.protectimus.com/blog/vpn-attacks-in-2026-fortinet-ivanti-cisco-why-passwords-are-not-enough/)
- Practitioner opinion: even with HTTPS and 2FA, exposing a login page publicly is undesirable — a commenter in [Coolify discussion #4975](https://github.com/coollabsio/coolify/discussions/4975)
- A sponsored counterpoint argues enterprises still need VPNs and warns of the hidden costs of going ZTNA-only — [Cybersecurity Dive (sponsored)](https://www.cybersecuritydive.com/spons/zero-trust-is-the-future-but-enterprises-still-need-their-vpns/829864/)

### Inferences
- Tailscale is not a "legacy VPN" in NIST's sense. It is closer to the device agent/gateway model: per-node ACLs, identity from the IdP, and no listening VPN concentrator on the server. That model meets NIST requirement 4 (not discoverable) better than an SSO portal does.
- An SSO-gated public app is NIST's resource portal model. It is legitimate zero trust, and Google runs its whole enterprise this way, but the proxy, the OIDC callback handler and the app's own unauthenticated routes are exposed to the internet. Its safety depends on the auth proxy being correct, and on no route bypassing it (for example Coolify's direct published ports or a second Traefik router).
- "VPN lateral movement" mostly hurts flat VPNs. A tailnet with default-deny grants and tags limits it. A tailnet left on the default allow-all policy does not.
- For a small team, the main practical difference is where a bug hurts. A bug in a pre-auth web endpoint, or in an SSO proxy misconfiguration, can be reached by anyone on the internet. A bug in Tailscale's control plane or client (see Section 6) can be reached only by tailnet members or by Tailscale's infrastructure.

### Gaps
- I found no authoritative study quantifying breach rates for "SSO-proxied public" vs "overlay-only" for small deployments. The comparison is qualitative.
- The DBIR 2026 figures are secondary and unverified.

## 3. Practical tradeoffs: who needs access, client burden, mobile, sharing, webhooks

### Takeaway
Tailscale suits staff on managed devices and admin and machine traffic. It requires a client on every device: there are mobile apps, but no browser-only path. Public SSO suits anyone with a browser, including partners and BYOD. Third-party webhooks such as GitHub and Stripe cannot join a tailnet. They need a public endpoint: either a Funnel path or a public route that is excluded from SSO and authenticated by the webhook signature.

### Cited Findings
- NIST notes that the portal model needs no software on client devices and is more flexible for BYOD and collaboration across organisations. The trade-off is less device visibility — [NIST SP 800-207 §3.2.3](https://doi.org/10.6028/NIST.SP.800-207)
- Funnel can receive webhooks: public services can reach a Funnel route, so GitHub or Stripe webhooks can target the Funnel URL and path. A shared Funnel device with a custom name keeps the URL stable for a team — [Tailscale: Funnel examples](https://tailscale.com/docs/reference/examples/funnel)
- Path-scoped Funnel example: a Kubernetes-operator Funnel Ingress publishes only one Stripe webhook path. Unlisted paths have no handler, so the rest of the API stays tailnet-only, and the Stripe signing secret authenticates each call — [example PR](https://github.com/mycurelabs/monobase-infra/pull/467)
- Practitioner checklist:
  - Funnel is the "smaller default" for making an app public. A self-managed public reverse proxy is a larger surface.
  - "a private host does not protect a public Funnel URL", so app-level auth, input validation and rate limits are still needed.

  — [Arcjet: Protecting self-hosted Coolify apps (updated Aug 25, 2026)](https://arcjet.com/learn/secure-coolify-apps)
- Shared external users (a node shared into another tailnet) count as tailnet traffic and receive Serve identity headers. This is one way to give a partner access without making them a member — [Tailscale: Serve](https://tailscale.com/kb/1312/serve)
- tsidp is Tailscale's experimental OIDC IdP for tailnet identities. To log into SaaS outside the tailnet, it must run with Funnel. It is under active development with breaking changes, and an open issue reports the Funnel authorise path rejecting requests — [tsidp repo](https://github.com/tailscale/tsidp); [issue #15799](https://github.com/tailscale/tailscale/issues/15799)
- CI to Coolify over the tailnet:
  - GitHub OIDC workload identity federation (no keys to rotate) plus `tailscale/github-action`, then POST to Coolify's deploy API on the tailnet IP.
  - Ephemeral CI nodes connect slowly, so keep the `ping:` input.
  - The deploy API must be called with POST; GET returns 405.

  — [Coolify discussion #4975, runbook posted Oct 14, 2026](https://github.com/coollabsio/coolify/discussions/4975)

### Inferences
- **Employees on Entra-joined or Intune-managed devices:** either works. Tailscale additionally gives posture checks and admin protocols beyond HTTP (SSH, Postgres).
- **External customers:** must be public with app-level auth. Neither a tailnet nor workforce Entra SSO fits.
- **Partners and contractors:** public with Entra SSO, using guest/B2B accounts. This is usually easier than device enrolment.
- **Webhooks and OAuth callbacks from SaaS:** these always force at least one public route, which must be exempt from interactive SSO and verified by HMAC signature.
- **Sharing links** (for example, previews for a client) do not work on tailnet-only apps unless the viewer installs Tailscale or Funnel is used.
- **Mobile:** Tailscale has iOS and Android clients, but running Tailscale alongside a corporate VPN or always-on profile can conflict. Not verified this session.

### Gaps
- I did not fetch a primary source on Tailscale mobile client limits (for example, one VPN profile at a time on iOS and Android).
- There is no primary Tailscale doc on `--set-path` for Funnel in this session. Path-scoped Funnel is shown only via the K8s-operator example.

## 4. Hybrid patterns and Coolify specifics

### Takeaway
The consensus layering has three tiers:
- **Admin plane, tailnet-only:** the Coolify dashboard on 8000, realtime on 6001, terminal on 6002, plus SSH and databases.
- **Internal web tools:** public through Traefik with an Entra-backed auth proxy (oauth2-proxy forward-auth, Cloudflare Access, or Entra App Proxy). Alternatively tailnet-only through Serve.
- **Customer apps:** fully public with app-level auth.

Coolify has no built-in IP allow-listing for its dashboard domain. Docker's iptables bypass UFW, and Compose port overrides append rather than replace. Each of these has burned practitioners.

### Cited Findings
**Coolify dashboard on the tailnet only**
- Binding via `.env`:
  - Set `APP_PORT=<tailscale-ip>:8000` and `SOKETI_PORT=<tailscale-ip>:6001` in `/data/coolify/source/.env`, then run `upgrade.sh`.
  - Setting only `APP_PORT` leaves the realtime service exposed.

  — [Coolify discussion #4031](https://github.com/coollabsio/coolify/discussions/4031)
- Binding via a compose override:
  - Coolify keeps `/data/coolify/source/docker-compose.custom.yml` across upgrades.
  - Compose appends override `ports` instead of replacing them, so the docs' example left `0.0.0.0:8000` published (reported on 4.4.6). The fix is the `!override` tag.
  - The container port is now 8080 (8000→8080; older versions used 80).
  - Verify that `docker ps` shows `100.x.y.z:8000->8080`, and that the public IP fails `nc -vz` from off the tailnet.

  — [Coolify discussion #10303](https://github.com/coollabsio/coolify/discussions/10303); [Taner: Securing Coolify with Tailscale](https://taner-dev.com/articles/securing-coolify)
- Firewall gotchas:
  - Docker rewrites iptables, which breaks UFW. Use `ufw-docker` and `DOCKER-USER` rules.
  - Rules must match dport 8080, not 8000, because DNAT happens before FORWARD: "A rule for 8000 matches nothing."
  - Cover all of 8000, 6001 and 6002.
  - UFW can silently flip to `ENABLED=no` after edits.
  - A cloud-provider firewall sits in front of Docker's iptables and is unaffected by them.

  — [Coolify discussion #4975](https://github.com/coollabsio/coolify/discussions/4975); [Hetzner hardening write-up](https://blog.jakesaunders.dev/self-host-coolify-on-hetzner/)
- Once a domain is set for the dashboard, it is also reachable through Traefik on 443. Coolify has no built-in way to IP-restrict that route. A workaround is to set the dashboard domain to the tailnet (`ts.net`) name so Traefik only routes that host — [Coolify discussion #10303](https://github.com/coollabsio/coolify/discussions/10303)
- Runbook pattern (Oct 2026), with Tailscale on the host rather than a sidecar:
  - `tailscale up --accept-dns=false` so containers keep the host resolver.
  - Tag the host (for example `tag:hosting`) and disable key expiry.
  - ACLs: members get full access, CI gets port 8000 only, and policy `tests` make a bad policy fail on save.
  - `tailscale serve --bg --https=443 http://127.0.0.1:8000` gives a `ts.net` HTTPS dashboard.
  - Public UFW allows only 80/443; SSH is allowed only on `tailscale0`.

  — [Coolify discussion #4975](https://github.com/coollabsio/coolify/discussions/4975)
- Install Tailscale first (`tailscale up --ssh`, which delegates SSH auth to the IdP), disable public password SSH, and run the Coolify installer over the tailnet. Allow Docker bridge subnets to the gateway, or UFW breaks Coolify's own containers. "Do not funnel port 8000" — [Arcjet (updated Aug 2026)](https://arcjet.com/learn/secure-coolify-apps)
- The first visitor to a fresh Coolify dashboard becomes root, so lock it down immediately after install — [Taner](https://taner-dev.com/articles/securing-coolify) (via search summary)
- Native Tailscale integration in Coolify is an open feature request with no maintainer response as of Oct 2026 — [Coolify discussion #4975](https://github.com/coollabsio/coolify/discussions/4975)

**Identity-layer options for "internal tools public behind Entra SSO"**
- oauth2-proxy has a dedicated Microsoft Entra ID provider:
  - Fully OIDC-compliant, handles group overage, and supports multi-tenant apps.
  - Can restrict by `allowed_groups` (Entra group object IDs).
  - Runs as Traefik forward-auth. Workload-identity federated credentials can replace a client secret.

  — [oauth2-proxy: Microsoft Entra ID provider](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/ms_entra_id/); [oauth2-proxy repo](https://github.com/oauth2-proxy/oauth2-proxy)
- Cloudflare Access with Entra:
  - Entra is the IdP, with optional group support and SCIM, and an "Azure Groups" selector by object ID.
  - Entra Conditional Access can be enforced via authentication contexts. This needs the `Policy.Read.ConditionalAccess` application permission and the "Azure AD – Auth context" selector.

  — [Cloudflare: Entra ID Conditional Access in Access](https://developers.cloudflare.com/cloudflare-one/tutorials/entra-id-conditional-access/); [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/cloudflare-conditional-access-policies)
- Entra Application Proxy:
  - Uses outbound-only connectors and pre-authenticates every request with Entra (MFA and Conditional Access) before forwarding.
  - "Passthrough" mode disables pre-auth and exposes the app.
  - Requires P1/P2.
  - Entra Private Access extends this to any port or protocol via the Global Secure Access client.

  — [Microsoft Learn: Application proxy overview](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy)

### Inferences
Proposed tiering for a Coolify host:
- **Tailnet-only:**
  - The Coolify UI and API (8000/6001/6002), bound to the tailnet IP with `!override` or served via `tailscale serve` from 127.0.0.1.
  - SSH via Tailscale SSH or sshd bound to `tailscale0`.
  - Databases: never publish ports. Reach them over the tailnet or a Coolify-internal network.
  - CI deploy calls, from tagged ephemeral nodes using GitHub OIDC.
- **Public behind Entra SSO:**
  - Staff-facing web tools, through Traefik with an oauth2-proxy forward-auth middleware, or through Cloudflare Access (Tunnel or proxied) with Entra.
  - Use Conditional Access (P1) for MFA and compliant-device rules.
  - Explicitly exempt and signature-verify any webhook or callback paths.
- **Public with app auth:** customer-facing apps.
- **Tailscale on the host vs sidecar:**
  - Host install covers SSH and the dashboard and is what the practitioner runbooks use.
  - A per-app sidecar gives each app its own tailnet identity, tag and ACL. It suits "this one internal tool is tailnet-only" without touching Traefik, at the cost of one tagged resource per app (50 included, then $1/month each).
- **Combining layers:** an internal tool can be tailnet-only and also run SSO (or trust Serve identity headers). This is defence in depth, but it doubles the operational surface.

### Gaps
- No Coolify primary doc was found on binding Traefik entrypoints to the Tailscale IP: separate private and public entrypoints, with a router per entrypoint. Feasible in Traefik, but undocumented in Coolify sources found.
- The Tailscale Docker sidecar parameters (`TS_AUTHKEY`, `TS_SERVE_CONFIG`, `TS_STATE_DIR`, userspace vs `NET_ADMIN`/`tun`) were not retrieved: the pages fetched were index pages. See [Tailscale Docker docs](https://tailscale.com/kb/1282/docker).
- Coolify preview deployments and per-PR URLs behind SSO (wildcard callback handling) were not researched.

## 5. Cost and licensing at small-team scale

### Takeaway
At about 10 users, the options are cheap:
- **Tailscale:** Personal is free but non-commercial and limited to 6 users. Standard is $8/seat/month and includes SCIM and Intune posture. Premium is $18 and adds log streaming and JIT.
- **Cloudflare Access:** free up to 50 users, including Entra as IdP.
- **Entra Conditional Access:** needs P1, at $7/user/month after the July 2026 increase, or comes included in M365 Business Premium or E3.

A typical hybrid (Tailscale Standard for admins, free Cloudflare Access or oauth2-proxy for staff tools, Entra P1 via an existing M365 bundle) costs roughly $8 per admin per month plus whatever M365 already covers.

### Cited Findings
- Tailscale's current lineup:

  | Plan | Price | Users | Notes |
  |---|---|---|---|
  | Personal | $0 | 6 | Non-commercial only; 50 tagged resources; 3 ACL groups |
  | Standard | $8/user/mo | Unlimited | 10 ACL groups |
  | Premium | $18/user/mo | Unlimited | 300 ACL groups; log streaming and network flow logs; advanced SSH; JIT access |
  | Enterprise | Custom | Custom | |

  Other details:
  - Billing is per seat, not per active user.
  - Extra tagged resources cost $1/month each.
  - Starter was renamed Standard at a "slightly increased" price.
  - Legacy self-serve plans will migrate "after the first year."
  - Limits on groups and tags are not yet enforced.

  — [Tailscale pricing](https://tailscale.com/pricing)
- A third-party source says Standard was formerly Starter at $6 annual or $7 monthly, and the free plan was folded together with the old Personal Plus — [wz-it (third-party)](https://wz-it.com/en/blog/tailscale-pricing-2026-headscale-netbird-self-hosted/); [birdhost (third-party)](https://birdhost.de/en/blog/tailscale-preiserhoehung-2026-alternative)
- Entra ID list prices:
  - P1 is $7/user/month (annual) and P2 is $10, after a July 1, 2026 increase from $6 and $9.
  - P1 includes Conditional Access and Application Proxy. P2 adds ID Protection (risk-based Conditional Access) and PIM.
  - M365 Business Premium and E3 include P1; E5 includes P2.

  These are third-party pages, said to be checked against Microsoft in Oct 2026; confirm at [Microsoft Entra pricing](https://www.microsoft.com/en-us/security/business/microsoft-entra-pricing) — [redresscompliance](https://redresscompliance.com/microsoft-entra-id-pricing-buyer-guide); [zerotrustcost](https://zerotrustcost.com/microsoft-entra-pricing)
- Entra Application Proxy requires P1/P2 — [Microsoft Learn: App proxy](https://learn.microsoft.com/en-us/entra/identity/app-proxy/overview-what-is-app-proxy) (via search summary)
- Cloudflare Zero Trust:
  - Free for up to 50 users, with 24h log retention and community support.
  - Pay-as-you-go is $7/user/month with 30-day logs and an SLA. Contract plans have 6-month logs.
  - Going past 50 users reportedly moves the whole organisation to paid.
  - Cloudflare's own pages disagree on whether the $7 is billed monthly or annually.

  These are third-party trackers; the official page did not render — [zerotrustcost](https://zerotrustcost.com/cloudflare-zero-trust-pricing); [costbench](https://costbench.com/software/business-vpn/cloudflare-zero-trust/free-plan/); [Cloudflare plans](https://www.cloudflare.com/plans/zero-trust-services/)
- oauth2-proxy is open source and free — [oauth2-proxy repo](https://github.com/oauth2-proxy/oauth2-proxy)

### Inferences
Worked monthly costs at list price:

| Users | Tailscale Standard | Tailscale Premium | Entra P1 | Cloudflare Access |
|---|---|---|---|---|
| 5 | $40 | $90 | $35 | $0 |
| 10 | $80 | $180 | $70 | $0 |
| 25 | $200 | $450 | $175 | $0 |

Entra P1 is often $0 extra if the team already has M365 Business Premium. Cloudflare Access stays at $0 up to 50 users.

- Free Entra (no P1) still supports OIDC sign-in, so oauth2-proxy or Cloudflare Access can do SSO and group gating without P1. Conditional Access, meaning MFA policy and compliant-device checks, needs P1.
- The Personal plan's non-commercial restriction rules it out for a company. The realistic floor is Standard.

### Gaps
- Official Cloudflare pricing text was not retrievable (a JS-rendered page). The figures are from third parties.
- Entra prices come from third-party aggregators, not Microsoft's page directly.

## 6. Tailscale incidents and vulnerabilities (for balance)

### Takeaway
Tailscale publishes a detailed, frequent bulletin stream: 9 in 2023, 13 in 2024, 8 in 2025 and 12 so far in 2026. Most are server-side fixes or narrow-feature bugs. A meaningful minority are access-control bypasses that hit exactly the features a hybrid design leans on: Tailscale SSH, Serve/Funnel, Tailnet Lock, shared subnet routers and identity/domain handling. Clients must be kept updated (1.98.9 or later is needed for several 2026 fixes).

### Cited Findings
All from [Tailscale Security Bulletins](https://tailscale.com/security-bulletins). Only TS-2023-003 states a severity (Medium, CVE-2023-28436).

**Access-control and identity bugs most relevant to this design**

| Bulletin | Issue | Fix |
|---|---|---|
| TS-2025-004 (May 2025) | Unrelated users on shared public email domains could land in the same tailnet (664 tailnets) | User approval made default from May 22, 2025 |
| TS-2025-006 (Oct 2025) | Externally shared subnet routers, exit nodes and app connectors ignored ACL protocol filters | Server-side |
| TS-2025-007 (Nov 2025) | A race let a one-off auth key register multiple nodes | Server-side |
| TS-2025-008 (Nov 2025) | Nodes running without a state directory skipped Tailnet Lock signature checks. Relevant to container/sidecar deployments without `--statedir` | 1.90.8 |
| TS-2026-002 (May 2026) | An empty request to the web UI `/api/routes` cleared exit-node and subnet settings without grants (1.56.0 to before 1.98.0) | 1.98.0 |
| TS-2026-006 (Jun 2026) | SSH as numeric UID 0 bypassed ACL root restrictions | 1.98.9 |
| TS-2026-009 (Jul 2026) | An SSH username starting with `-` was parsed as a `getent` flag, giving root with `autogroup:nonroot` | 1.98.9 |
| TS-2026-004 / -005 (Jun 2026) | SSH socket forwarding and Serve could reach privileged Unix sockets | 1.98.9 |
| TS-2026-007 (Jul 2026) | Tailscale Services IPs accepted traffic on unadvertised ports, reaching loopback-bound listeners | 1.98.9 |
| TS-2026-011 (Aug 2026) | 4via6 routing could reach host loopback and cloud metadata | 1.102.3 |

**Serve and Funnel specific**

| Bulletin | Issue | Fix |
|---|---|---|
| TS-2024-001 (Jan 2024) | Serve/Funnel could expose files the local user couldn't read | Windows 1.52, Linux 1.54 |
| TS-2026-008 (Jul 2026) | A request path not starting with `/` caused a CPU-pinning DoS in Serve/Funnel | 1.98.9 |
| TS-2024-012 (Oct 2024) | Funnel abused to host phishing (abuse, not a code bug) | — |

**Logging and secrets hygiene**

| Bulletin | Issue | Fix |
|---|---|---|
| TS-2025-005 | MDM auth keys uploaded to Tailscale's log server (macOS/iOS) | 1.86.4 |
| TS-2026-003 | Full OAuth access tokens written to audit logs (Mar 1 to May 29, 2026) | Server-side |
| TS-2026-010 | SSH `acceptEnv` values exposed on the command line and in logs | 1.102.1 |
| TS-2024-008 | About 14% of audit and flow logs dropped | Fixed Jun 14, 2024 |

**Identity-binding issues**

| Bulletin | Issue | Fix |
|---|---|---|
| TS-2023-004 | Tailnets tied to GitHub org names could be inherited after a rename (up to 1,305 tailnets) | Server-side, Mar 30, 2023 |
| TS-2023-009 | Google Workspace alias accounts kept access after the account was removed | Server-side, Dec 21, 2023 |
| TS-2024-006 | An SSO migration locked out invited users | Reverted May 23, 2024 |

**Contrast with classic VPN appliances**
- CISA alerted on exploited Fortinet and Ivanti pre-auth flaws in 2026 — [CISA Jan 2026](https://www.cisa.gov/news-events/alerts/2026/01/28/fortinet-releases-guidance-address-ongoing-exploitation-authentication-bypass-vulnerability-cve-2026); [CISA Oct 2026](https://www.cisa.gov/news-events/alerts/2026/10/13/cisa-urges-patching-newly-exploited-vulnerability-ivanti-connect-secure)

### Inferences
- None of the Tailscale bulletins found is an unauthenticated, internet-reachable RCE of the kind seen in SSL-VPN appliances. Most require tailnet membership, a specific feature, or a control-plane bug. Tailscale nodes expose no listening pre-auth service to the internet (Funnel aside).
- On the other side of the ledger, the coordination server is a trusted third party. Several bulletins (TS-2023-004, TS-2025-004, TS-2025-006, TS-2025-007) were control-plane logic errors that customers could not have prevented. Tailnet Lock exists to reduce exactly that trust.
- Operational implications:
  - Pin a minimum client version (1.102.x or later as of Oct 2026) on the Coolify host and any sidecars.
  - Run sidecars with a persistent state dir.
  - Avoid `autogroup:nonroot`-style SSH assumptions.
  - Don't rely on Funnel or Serve as the only control in front of a sensitive backend.
- An SSO proxy (oauth2-proxy, Cloudflare Access) has its own vulnerability history, which was not researched here. A fair comparison would need those CVE lists too.

### Gaps
- The bulletin page was truncated at TS-2023-001, so its fix detail is missing.
- oauth2-proxy, Cloudflare Access and Entra Application Proxy vulnerability histories were not collected for a side-by-side comparison.
- The Ivanti CVE identifier in secondary sources ("CVE-2026-104935") looks malformed. Rely only on the CISA alert.
