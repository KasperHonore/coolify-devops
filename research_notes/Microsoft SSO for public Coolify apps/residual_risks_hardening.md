# Residual risks of exposing a self-hosted Coolify server's apps publicly behind SSO, and hardening

Scope: what an SSO layer (e.g. Entra ID through an identity-aware / forward-auth proxy such as oauth2-proxy, Authentik or Authelia in front of Traefik) does NOT protect on a public Coolify host. Generic; no real server named. Researched October 2026. One search (about origin-IP bypass and Cloudflare authenticated origin pulls) was refused by the tool's safeguards, so that topic is covered only by inference (see Gaps).

## Attack surface that remains: reverse proxy, auth proxy, Coolify itself, exposed ports

### Takeaway
SSO only helps where requests actually pass through the auth middleware. The proxy that enforces it (Traefik), the auth proxy (oauth2-proxy/Authentik), and Coolify's own control plane all had serious bypass or RCE advisories in 2025–2026. On top of that, Docker-published ports and Coolify's own ports (8000/6001/6002, SSH) sit completely outside the SSO path. Each of these layers needs its own patching and its own network controls.

### Cited Findings

**Traefik (the component that enforces the middleware)**
- CVE-2025-32431 (NVD CVSS 9.1; the GitHub advisory rates it High): a path containing `/../` can reach a backend exposed by a different router and skip that router's middleware chain. Fixed in 2.11.24 / 3.3.6 / 3.4.0-rc2. Sources disagree on the 2.11 fix version (2.11.23 vs 2.11.24) — [Safeguard](https://safeguard.sh/resources/blog/cve-2025-32431-traefik-pathprefix-middleware-bypass)
- CVE-2025-47952: URL-encoded strings in path-matcher routes (Path/PathPrefix/PathRegex) reach other routers' backends and bypass security middleware. Unauthenticated and network-exploitable — [SentinelOne](https://www.sentinelone.com/vulnerability-database/cve-2025-47952/)
- CVE-2025-66490 / GHSA-gm3x-23wp-hc2c (CVSS 6.5): rules are evaluated before the path is decoded or normalized, then the decoded path is forwarded. Encoded `/`, `\`, Null, `;`, `?` or `#` therefore skip the middleware chain (example: `/admin%2F`). Affects ≤2.11.31 and ≤3.6.2; fixed in 2.11.32 / 3.6.3 — [GitHub advisory](https://github.com/traefik/traefik/security/advisories/GHSA-gm3x-23wp-hc2c)
- GHSA-6384-m2mw-rf54: with ForwardAuth `trustForwardHeader=false`, Traefik did not strip an attacker-supplied `X-Forwarded-Prefix`, so an auth service that trusts that header can be bypassed. Affects ≤2.11.42, ≤3.6.13; fixed in 2.11.43 / 3.6.14 / 3.7.0-rc.2 (published Apr 24, 2026) — [GitHub advisory](https://github.com/traefik/traefik/security/advisories/GHSA-6384-m2mw-rf54)
- Follow-up GHSA-3q9r-p662-5j8m: after that fix, `X-Forwarded-Port` was still built from the unsanitized request. An unauthenticated attacker could send port 443 to the auth service over plain HTTP and bypass port-based checks. I did not confirm the fixed version — [GitHub advisory](https://github.com/traefik/traefik/security/advisories/GHSA-3q9r-p662-5j8m)
- CVE-2026-32695 (7.7) is a Knative-provider rule injection, fixed in 3.6.11. It is not relevant to Coolify's Docker provider. Some aggregators mislabel it as a forward-auth bypass — [Traefik security update announcement](https://community.traefik.io/t/new-security-update-for-traefik-2-11-2-11-41-3-6-3-6-11-and-3-7-3-7-0-ea-2/29759); [Strix](https://www.strix.ai/cve/CVE-2026-32695)

**Auth proxies**
- oauth2-proxy CVE-2025-54576 (CVSS 9.1): `skip_auth_routes` matched the full URI including the query string, so `/foo/critical?param=/bar` satisfied `^/foo/.*/bar$`. Fixed in v7.11.0. Only affects deployments that configure `skip_auth_routes` — [GitLab advisory](https://advisories.gitlab.com/golang/github.com/oauth2-proxy/oauth2-proxy/v7/CVE-2025-54576/); [CCB Belgium](https://ccb.belgium.be/advisories/warning-critical-authentication-bypass-vulnerability-oauth2-proxy-can-lead-attackers); [Red Hat](https://access.redhat.com/security/cve/cve-2025-54576)
- oauth2-proxy CVE-2025-64484: identity headers were stripped only in their hyphenated form. Underscore variants (`X_Forwarded_Email`) passed through, and backends that normalize `_` to `-` trusted the spoofed identity — [cve.imfht oauth2-proxy list](https://cve.imfht.com/product/oauth2-proxy?lang=en); [cybersecuritynews](https://cybersecuritynews.com/oauth2-proxy-authentication-bypass/)
- oauth2-proxy CVE-2026-34457 (CVSS 9.1, Apr 14, 2026): in auth_request mode with `--ping-user-agent` or `--gcp-healthchecks`, any request with the health-check User-Agent was treated as authenticated on any path. Fixed in 7.15.2 — [GitLab advisory](https://advisories.gitlab.com/golang/github.com/oauth2-proxy/oauth2-proxy/CVE-2026-34457/); [OpenCVE](https://app.opencve.io/cve/CVE-2026-34457)
- Further oauth2-proxy CVEs published 2026-04-21: CVE-2026-40575 (X-Forwarded-Uri spoofing auth bypass, 9.1), CVE-2026-41059 (URL-fragment confusion in skip_auth_routes/regex, 8.2), CVE-2026-40574 (multi-`@` email claim bypasses email-domain check, 6.8). I did not confirm the fixed version — [cve.imfht oauth2-proxy list](https://cve.imfht.com/product/oauth2-proxy?lang=en)
- Authentik CVE-2026-25748 / GHSA-fj56-5763-j8pp (CVSS 8.6): forward auth on Traefik or Caddy with a malformed session cookie set none of the `X-Authentik-*` headers. Apps that don't strictly require those headers were then open. Affects ≤2025.10.3 and ≤2025.12.3; fixed in 2025.10.4 / 2025.12.4; no workaround — [GitHub advisory](https://github.com/goauthentik/authentik/security/advisories/GHSA-fj56-5763-j8pp)
- Authentik CVE-2024-47070: login bypass by spoofing `X-Forwarded-For`. LogicalTrust notes that authentik's Traefik guide set `trustForwardHeader: true`, so many instances copied that configuration — [LogicalTrust](https://logicaltrust.net/blog/2025/03/authentik-CVE-2024-47070.html)
- I did not research Authelia-specific CVEs (see Gaps).

**Coolify control plane**
- Censys (disclosure Jan 5, 2026) counted 52,650 internet-exposed Coolify hosts. Its advisory covers CVE-2025-64419 (9.7, compose build-pack command injection from an attacker-controlled repo, fixed in beta.445), CVE-2025-64420 (9.9, a low-privileged user can read the root SSH private key) and CVE-2025-64424 (9.4, command injection by members through git source fields). Censys rated exploitation "highly likely" — [Censys](https://censys.com/advisory/cve-2025-64424-cve-2025-64420-cve-2025-64419/)
- The Belgian CCB issued a "patch immediately" warning for Coolify — [CCB](https://ccb.belgium.be/advisories/warning-critical-coolify-vulnerabilities-patch-immediately)
- CVE-2025-66209 through 66213: command injection (database backup name, database import, file-storage mount path and others). Authenticated users who can manage apps or services get root on managed servers. Fixed in beta.451 — [0xrakan advisory repo](https://github.com/0xrakan/coolify-cve-2025-66209-66213); [Strix](https://www.strix.ai/cve/CVE-2025-66213)
- Lower-severity 2025 issues: CVE-2025-64425 (Host-header injection in password reset leads to account takeover), CVE-2025-64422 (the `/login` rate limit can be bypassed with `X-Forwarded-For`), CVE-2025-64423 (members can see admin invite links) — [wz-it overview](https://wz-it.com/en/blog/coolify-cve-security-vulnerabilities-update-2025-2026/); [SentinelOne](https://www.sentinelone.com/vulnerability-database/cve-2025-64420/)
- July 2026 batch: CVE-2026-34048 (9.9), where terminal websocket routes checked only that a user was logged in, not that they had terminal permission, so any team member could run commands on servers (fixed in beta.471). Also CVE-2026-34058 / 34057 (8.8, Livewire methods pass container IDs or names into SSH shell commands), CVE-2026-34038 (deploy-time command injection, env vars leak via logs, fixed in beta.469), CVE-2026-42147 (SSRF to internal and metadata URLs via the S3 endpoint test) — [Strix 34048](https://www.strix.ai/cve/CVE-2026-34048); [Strix 34058](https://www.strix.ai/cve/CVE-2026-34058); [NVD 34057](https://nvd.nist.gov/vuln/detail/CVE-2026-34057); [Strix 42147](https://www.strix.ai/cve/CVE-2026-42147)
- CVE-2026-41896 / GHSA-w8wm-r924-f65v (CVSS 7.5, PR:N): `manual_webhook_secret_github` is empty by default. PHP's `hash_hmac()` treats a null key as an empty string, so anyone can forge `X-Hub-Signature-256` and trigger deployments without authentication. Fixed in 4.0.0-beta.474 — [Strix](https://www.strix.ai/cve/CVE-2026-41896)

**Ports that bypass SSO entirely**
- Docker publishes ports to `0.0.0.0` and `[::]` by default. Docker's docs say "Publishing container ports is insecure by default." Binding to `127.0.0.1` restricts access to the host, but before Docker 28.0.0 hosts on the same L2 segment could still reach localhost-published ports — [Docker docs: port publishing](https://docs.docker.com/engine/network/port-publishing/)
- Docker and ufw are "incompatible". Published-port traffic is NAT-diverted "before it goes through the ufw firewall settings", so it effectively ignores ufw. Docker says you should not edit its rules, and "it is not possible to completely prevent Docker from creating firewall rules" — [Docker docs: packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- Coolify's required ports are 22 (SSH), 80 (HTTP plus ACME), 443, 8000 (dashboard by IP), 6001 (realtime) and 6002 (web terminal). Once the dashboard is served on a domain through the proxy, "you can close public access to ports 8000, 6001, and 6002". Restrict SSH to the Coolify source address. A provider firewall is preferred because it blocks traffic before it reaches the host. Without one, use ufw-docker. Coolify's docs list public port mappings for apps or databases as ports you open per resource — [Coolify docs: firewall](https://coolify.io/docs/knowledge-base/server/firewall)

### Inferences
- Many of the proxy and auth-proxy bypasses (path normalization, header spoofing, `skip_auth_routes` regex, health-check exemptions) attack the seam between Traefik and the auth service. An app that also checks identity itself (for example by validating the token or requiring the identity header and rejecting requests without it) would have blunted several of them. Authentik CVE-2026-25748 explicitly hit apps that did not require `X-Authentik-*`.
- Coolify's own RCE CVEs mostly need a logged-in member. If the Coolify dashboard is itself put behind SSO and exposed, every SSO user who becomes a Coolify team member is a potential root on the host. Limit membership and keep the dashboard off the public internet where possible.
- A Coolify "public port" toggle on a database, or `ports:` in a compose file, publishes to 0.0.0.0. Because of the Docker/ufw interaction, a host firewall alone will not stop it. That makes this the most likely silent SSO bypass on a single-host setup.

### Gaps
- I found no Authelia-specific bypass CVEs because I didn't search for them (I ran out of search budget).
- I did not confirm fixed versions for oauth2-proxy CVE-2026-40575/41059/40574 or for Traefik GHSA-3q9r-p662-5j8m.
- I found no Caddy CVE data for 2023–2026; I didn't search for it.
- Coolify version numbering: the advisories reference 4.0.0-beta.4xx, while issue trackers mention "v4.0.0 stable" and 4.3.x. I did not establish how those map to the beta numbers.

## Routes that bypass SSO

### Takeaway
On Coolify the most concrete, documented bypass is PR preview deployments. Previews get their own routers and labels, and custom middleware (basic auth, forward auth) is not carried over to them; the GitHub issue reporting this has been open since 2024. Webhook endpoints are unauthenticated by design, and before beta.474 their HMAC check could be forged. Compose apps, manual-label apps and auth-proxy skip rules each give another way to end up with a router that lacks middleware.

### Cited Findings
- Coolify issue #2806, "No traefik basicauth middleware on PR previews" (reported on v4.0.0-beta.309, July 2024): the preview URL loads with no authentication. Still open with only triage labels, no maintainer fix and no workaround — [GitHub #2806](https://github.com/coollabsio/coolify/issues/2806)
- A September 2026 issue on Coolify 4.3.23 reports that, from reading the source, Coolify replaces custom labels on pull-request deployments. This is in this project's own tracker — [coolify-devops issue #1](https://github.com/KasperHonore/coolify-devops/issues/1)
- Preview routing bugs: a main app with several domains generates invalid preview router rules (#7915). `${PREVIEW_DOMAIN_SUFFIX}` was kept as literal text in labels, so requests fell through to `catchall@file` — [GitHub #7915](https://github.com/coollabsio/coolify/issues/7915); [erland/pwa-preview PR #31](https://github.com/erland/pwa-preview/pull/31)
- Middleware merging and leaking: custom middleware labels are not merged with the generated ones (#3754). In compose deployments Coolify writes its labels after the user's, so custom labels can be ignored (#3311). Service-defined middlewares leak to auto-generated `https-N` routers (#9886). The suggested route is the `coolify.traefik.middlewares=<name>@file` label, which opts every auto-router into a file-defined middleware — [#3754](https://github.com/coollabsio/coolify/issues/3754); [#3311](https://github.com/coollabsio/coolify/discussions/3311); [#9886](https://github.com/coollabsio/coolify/issues/9886)
- Coolify docs: generated proxy labels exist only while label management is automatic. In manual mode you must both define and attach the middleware to the `https-0-<uuid>` router, appending to any existing middleware list rather than replacing it. Docker Compose apps and services "use labels in their Compose file", so they get no generated labels — [Coolify docs: basic auth](https://coolify.io/docs/knowledge-base/proxy/traefik/basic-auth)
- Preview domains default to `{{pr_id}}.{{domain}}` and need a wildcard DNS record pointing at the server. Preview env vars are a separate group — [Coolify docs: preview deployments](https://coolify.io/docs/applications/deployments/preview-deployments)
- Webhooks: CVE-2026-41896 let anyone trigger deployments by forging the signature, because the secret is empty by default (above) — [Strix](https://www.strix.ai/cve/CVE-2026-41896)
- Health checks and skip rules: oauth2-proxy's health-check User-Agent exemption (CVE-2026-34457) and its `skip_auth_routes` regex bugs (CVE-2025-54576, CVE-2026-41059) are bypasses created by the very exemptions operators add for health checks and APIs — [GitLab 34457](https://advisories.gitlab.com/golang/github.com/oauth2-proxy/oauth2-proxy/CVE-2026-34457/); [GitLab 54576](https://advisories.gitlab.com/golang/github.com/oauth2-proxy/oauth2-proxy/v7/CVE-2025-54576/)
- Host header: Coolify CVE-2025-64425 (password-reset Host-header injection) shows the dashboard trusted the Host header — [wz-it overview](https://wz-it.com/en/blog/coolify-cve-security-vulnerabilities-update-2025-2026/)

### Inferences
- If SSO is attached per app with labels, it fails open: forget the label, switch to compose, or open a PR preview, and the app is public. A file-defined middleware attached to every router, or SSO enforced in front of Traefik, would fail closed instead.
- Wildcard DNS (`*.domain` pointing at the server) plus preview routers means any PR, including one from a fork if the source allows it, can get a public, unauthenticated URL. Previews should stay off for SSO-protected apps, or carry their own auth, until #2806 is fixed.
- Direct-IP access: requests to the server IP with an unknown Host header land on Traefik's catch-all. Ports 8000/6001/6002 serve the dashboard by IP unless closed. Any app with a published port is reachable at IP:port with no SSO.

### Gaps
- I found no official Coolify statement on whether forward-auth middleware attached via `coolify.traefik.middlewares` applies to preview routers.
- I found no source on how GitHub/GitLab webhook routes interact with an SSO middleware placed on the dashboard domain. In principle the dashboard's webhook path has to stay reachable without SSO, but I did not verify this.

## Scanning and discoverability (CT logs, Shodan/Censys)

### Takeaway
Every Let's Encrypt certificate for each subdomain, preview hosts included, is published to Certificate Transparency logs within seconds to minutes, and automated scanners have been measured hitting new names within minutes. Internet-wide scanners already fingerprint Coolify (about 52.6k hosts per Censys), so assume a new app gets probed before anyone uses it.

### Cited Findings
- CT logging happens within seconds of issuance. Chrome requires static/tiled logs to include a certificate within one minute (RFC 6962 logs: up to 4 hours). The entry can appear before DNS resolves — [Max Intel CT OSINT 2026](https://maxintel.org/ct-osint-guide-2026.html); [packet.guru](https://packet.guru/blog/certificate-transparency-subdomains)
- A CT honeypot study (IMC 2018) saw scanning traffic 73 seconds to 3 minutes after a certificate was issued — [inventivehq](https://inventivehq.com/blog/subdomain-discovery-using-certificate-transparency-logs)
- Criminals use CT data "to find new services to attack, often within minutes" of issuance. SANs expose staging and internal names — [Red Sift](https://redsift.com/blog/certificate-transparency-should-be-the-key-aspect-of-your-cryptographic-discovery-strategy)
- crt.sh queries such as `%.domain` need no authentication, Certstream streams issuances in real time, and CT recon is passive and invisible to the target — [inventivehq](https://inventivehq.com/blog/subdomain-discovery-using-certificate-transparency-logs); [reconshield](https://reconshield.in/blog/certificate-transparency-logs-explained)
- Censys indexed 52,650 exposed Coolify hosts — [Censys](https://censys.com/advisory/cve-2025-64424-cve-2025-64420-cve-2025-64419/)
- Mitigation: a wildcard certificate needs the DNS-01 challenge (Traefik can only get wildcards that way). Coolify documents it for Traefik and Caddy as of Apr 2026, using a zone-scoped DNS API token. `*.domain` covers only one level, not the apex or `a.b.domain` — [Coolify docs: wildcard certs](https://coolify.io/docs/core/networking/proxy/traefik/wildcard-certs); [Coolify docs: DNS challenge](https://coolify.io/docs/core/networking/proxy/traefik/dns-challenge); [Discussion #8987](https://github.com/coollabsio/coolify/discussions/8987)
- Defenders can watch CT logs for their own domains, for example with CertSpotter alerts — [inventivehq](https://inventivehq.com/blog/subdomain-discovery-using-certificate-transparency-logs)

### Inferences
- A wildcard certificate keeps individual app and preview hostnames out of CT logs, but it is not a security control. Names still leak through DNS, links and Referer headers, and wildcard DNS makes every name resolve anyway. It also means a DNS-edit API token now lives in the Traefik container, which raises the stakes of a proxy compromise.
- Two-level preview hosts (`123.preview.domain`) need their own `*.preview.domain` certificate. Otherwise each preview gets a per-host certificate and shows up in CT.

### Gaps
- I found no Shodan-specific Coolify fingerprint data; the Censys count is the only figure.

## Hardening steps

### Takeaway
Layer the defenses so that SSO is not the only thing standing between the internet and the apps. Use a provider firewall that allows only 80/443 (and SSH from known IPs), never publish container ports to 0.0.0.0, keep the dashboard off the public internet, enforce SSO in a way that fails closed (on every router, previews included), and have apps validate identity themselves. Add a WAF and rate limiting, and patch Traefik, the auth proxy and Coolify on their own advisory feeds.

### Cited Findings
- Firewall: prefer the provider or cloud firewall, which drops traffic before it reaches Docker's NAT. Otherwise use ufw-docker. Close 8000/6001/6002 once the dashboard has a domain, restrict SSH by source, and "do not open ports that your server does not use" — [Coolify docs: firewall](https://coolify.io/docs/knowledge-base/server/firewall)
- Port binding: publish as `127.0.0.1:port:port`, or set `com.docker.network.bridge.host_binding_ipv4` / daemon `"ip"` to change the default host binding. Run Docker ≥28.0.0 so localhost-published ports cannot be reached from the same L2 segment. Remember that IPv6 `[::]` is also bound by default — [Docker docs: port publishing](https://docs.docker.com/engine/network/port-publishing/)
- WAF and IPS: the CrowdSec Traefik bouncer plugin with AppSec (`crowdsecurity/appsec-virtual-patching`, which updates daily, plus generic rules). Set `crowdsecAppsecFailureBlock: true` and `crowdsecAppsecUnreachableBlock: true` so it fails closed — [CrowdSec AppSec Traefik quickstart](https://docs.crowdsec.net/docs/next/appsec/quickstart/traefik/); [CrowdSec blog](https://www.crowdsec.net/blog/waf-traefik-crowdsec); [plugin example](https://github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin/blob/main/examples/appsec-enabled/README.md)
- Fail-closed middleware: define the forward-auth middleware in Traefik's dynamic file config and attach it with `coolify.traefik.middlewares=<name>@file`, so it does not depend on per-app labels — [Coolify discussion #3311 / issue #3754 thread summary](https://github.com/coollabsio/coolify/issues/3754)
- Auth-proxy configuration: avoid broad `skip_auth_routes`/`skip_auth_regex` and anchor every regex. Do not use `--ping-user-agent`/`--gcp-healthchecks` with auth_request. Do not set `trustForwardHeader: true` on forward auth unless a trusted proxy sits in front. Apps must reject requests that lack the identity headers — [GitLab 54576](https://advisories.gitlab.com/golang/github.com/oauth2-proxy/oauth2-proxy/v7/CVE-2025-54576/); [GitLab 34457](https://advisories.gitlab.com/golang/github.com/oauth2-proxy/oauth2-proxy/CVE-2026-34457/); [LogicalTrust](https://logicaltrust.net/blog/2025/03/authentik-CVE-2024-47070.html); [authentik GHSA-fj56-5763-j8pp](https://github.com/goauthentik/authentik/security/advisories/GHSA-fj56-5763-j8pp)
- Patching floors as of October 2026 (from the advisories above): Coolify ≥4.0.0-beta.474, Traefik ≥2.11.43 / ≥3.6.14 (check GHSA-3q9r-p662-5j8m for later), oauth2-proxy ≥7.15.2 and later for the April 2026 batch, authentik ≥2025.10.4 / 2025.12.4.
- Webhooks: set an explicit webhook secret on every application, because before beta.474 an empty secret was forgeable — [Strix](https://www.strix.ai/cve/CVE-2026-41896)
- Coolify accounts: most Coolify RCEs need a "member" account, so audit who has accounts (Censys/CCB guidance) — [CCB](https://ccb.belgium.be/advisories/warning-critical-coolify-vulnerabilities-patch-immediately); [Censys](https://censys.com/advisory/cve-2025-64424-cve-2025-64420-cve-2025-64419/)
- Basic auth "does not replace application accounts, role-based access, multi-factor authentication, or single sign-on". Store only bcrypt hashes in labels — [Coolify docs: basic auth](https://coolify.io/docs/knowledge-base/proxy/traefik/basic-auth)
- Wildcard certificates through DNS-01 with a zone-scoped token, to cut CT leakage — [Coolify docs: DNS challenge](https://coolify.io/docs/core/networking/proxy/traefik/dns-challenge)

### Inferences
- Defense in depth vs relying only on the IdP: the 2025–2026 record shows at least five independent auth-bypass classes in the enforcement path (Traefik path normalization, Traefik forwarded-header handling, auth-proxy skip-route regexes, auth-proxy header smuggling, auth-proxy health-check exemptions), plus a Coolify-level preview bug that drops middleware altogether. None of them is an Entra ID flaw. The IdP can be sound and the apps still exposed, so app-level authorization (validate the token or header; deny when it is missing) is the backstop.
- Keep the Coolify dashboard off the public internet if possible: VPN, Tailscale, a Cloudflare Tunnel or Access, or IP allowlisting on the dashboard router. Its CVE density (several CVSS 9+ root-RCE bugs a year) makes it the highest-value target on the host.
- Turn PR previews off on SSO-protected apps, or check every preview URL in a private window, until preview routers are confirmed to carry the middleware.
- Add a periodic external check that tries every known hostname (from crt.sh), the bare IP and each open port without credentials and expects a redirect to the IdP or a 401/403. That turns "forgot the middleware" into an alert instead of a breach.
- Put a rate-limit middleware (Traefik `rateLimit`) on the auth endpoints and the dashboard, since Coolify's own `/login` rate limit could be bypassed (CVE-2025-64422). The Traefik `rateLimit` recommendation is general practice and not covered by any source I fetched.
- Run containers as non-root, use a read-only root filesystem where feasible, and don't mount the Docker socket into apps. Coolify's RCEs land as root on the host, so blast-radius reduction matters. These are standard practices; I fetched no source for them in this session.
- Back up offsite, outside the Coolify host's trust boundary, because CVE-2025-64420 exposed the root SSH key that also reaches managed servers.

### Gaps
- I could not research origin-IP bypass when the host sits behind Cloudflare's proxy (direct-to-IP requests, authenticated origin pulls, allowlisting Cloudflare IP ranges). The search was refused by the tool's safeguards; the recommendations above on this point are inference only.
- I did not fetch sources on Coolify's auto-update setting, unattended-upgrades, or Traefik's `rateLimit` and DDoS limits.
- I did not verify OWASP-specific guidance.
