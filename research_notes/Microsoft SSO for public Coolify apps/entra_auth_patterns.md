# Entra ID SSO patterns for self-hosted apps on a single Coolify/Traefik Docker host

Research date: 2026-10-20. All hostnames below are placeholders (`app.example.com`, `auth.example.com`); no real instance is named.

## 1. Forward-auth / identity-aware proxy options with Entra ID as OIDC provider, and how each is wired into Traefik/Coolify

### Takeaway
On a single Coolify host, the lowest-friction pattern is **oauth2-proxy (provider `entra-id`) as a Traefik `forwardAuth` middleware**, defined once as a Coolify proxy Dynamic Configuration file and attached per app with `<name>@file`. Authentik and Pomerium also work with Entra as the upstream IdP but are heavier. Coolify's docs cover Authentik only. Authelia cannot use Entra as an upstream IdP at all. traefik-forward-auth upstream is stale.

### Cited Findings

**Traefik forwardAuth mechanics**
- Traefik sends each request to the auth service first. A 2XX response lets the original request through. Any other status returns the auth server's response to the client. — [Traefik ForwardAuth reference](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/)
- The auth service receives `X-Forwarded-Method`, `-Proto`, `-Host`, `-Uri` and `-For`. Options include `authResponseHeaders`, `authResponseHeadersRegex`, `authRequestHeaders`, `addAuthCookiesToResponse`, `forwardBody` (which breaks streaming), `maxBodySize` and `authSigninURL`. — [Traefik ForwardAuth reference](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/)
- `trustForwardHeader` is marked deprecated, to be removed in the next major version. The recommended setup sets `forwardedHeaders.trustedIPs` on the entrypoint, which strips spoofed `X-Forwarded-*` headers, plus an explicit `trustForwardHeader: true`. Leaving it unset logs a warning and falls back to legacy behaviour. — [Traefik ForwardAuth reference](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/)
- An unlimited `maxBodySize`/`maxResponseBodySize` is flagged as a DoS and memory risk. Suggested sizes are about 1 MB for web apps, about 10 MB for APIs and about 100 MB for uploads. — [Traefik ForwardAuth reference](https://doc.traefik.io/traefik/reference/routing-configuration/http/middlewares/forwardauth/)

**How Coolify attaches middlewares**
- Standard applications: either keep generated labels, or switch Label management to "Managed manually" and append to the HTTPS router label, e.g. `traefik.http.routers.https-0-<resource-id>.middlewares=gzip,app-rate-limit@file,...`, keeping every existing middleware name. — [Coolify: Custom Middlewares](https://coolify.io/docs/knowledge-base/proxy/traefik/custom-middlewares)
- Docker Compose applications and services use the shorthand label `coolify.traefik.middlewares=<name>`. The docs show only a single name. — [Coolify: Custom Middlewares](https://coolify.io/docs/knowledge-base/proxy/traefik/custom-middlewares)
- Shared middlewares are defined at Servers > server > Proxy > Dynamic Configurations as a YAML file. The `@file` suffix refers to Traefik's file provider. Coolify recommends a file for middlewares shared across resources and labels for single-service ones. — [Coolify: Custom Middlewares](https://coolify.io/docs/knowledge-base/proxy/traefik/custom-middlewares)
- In manual label mode "you become responsible for every router, middleware, service, and certificate label". Coolify recommends staying in managed mode and using dynamic config plus a small reference label. Escaping of `$` in labels is a known gotcha (write `$$` if escaping is disabled). — [Coolify: Custom Middlewares](https://coolify.io/docs/knowledge-base/proxy/traefik/custom-middlewares)
- Historic issue: custom Traefik middleware labels on Compose/template deployments were overridden because Coolify generated its labels after the user's. Dockerfile deployments were not affected. — [Coolify Discussion #3311](https://github.com/coollabsio/coolify/discussions/3311)

**oauth2-proxy (recommended Entra path)**
- `provider="entra-id"` (added in v7.8.0) is "fully compliant with OIDC, with support for group overage and multi-tenant apps". The old `azure` provider is labelled "legacy and deprecated ... use Microsoft Entra ID if possible". — [oauth2-proxy Entra ID docs](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/ms_entra_id/); [oauth2-proxy Azure (Deprecated)](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/azure/); [oauth2-proxy CHANGELOG](https://github.com/oauth2-proxy/oauth2-proxy/blob/master/CHANGELOG.md)
- The old azure provider used `--azure-tenant` and `--resource`. The entra-id provider instead uses `--entra-id-allowed-tenant` / `entra_id_allowed_tenants`, plus `--entra-id-federated-token-auth` for Workload Identity (Kubernetes only, not relevant to Docker). — [oauth2-proxy CHANGELOG / releases search summary](https://github.com/oauth2-proxy/oauth2-proxy/releases); [oauth2-proxy Entra ID docs](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/ms_entra_id/)
- Later fixes: Entra refresh-token fix (v7.9.0, #3031). In newer releases (#3535), Graph errors during group overage are surfaced "instead of logging in with an incomplete group set". — [oauth2-proxy CHANGELOG](https://github.com/oauth2-proxy/oauth2-proxy/blob/master/CHANGELOG.md)
- The official Traefik integration (written for Traefik v2) offers two patterns:
  - (a) forwardAuth to `/oauth2/auth`, which returns only 202 or 401, plus an `errors` middleware for `401-403` that sends to `/oauth2/sign_in?rd={url}`, with `statusRewrites "401": 302` so browsers follow the redirect.
  - (b) forwardAuth to oauth2-proxy's root with `--upstream=static://202` and `--reverse-proxy=true`. oauth2-proxy then issues the sign-in redirect itself. A second middleware pointing at `/oauth2/auth` gives 401 without a redirect, for APIs.
  - Both patterns need `--reverse-proxy`. A router must send `PathPrefix(/oauth2/)` on each protected host to oauth2-proxy.
  - — [oauth2-proxy Traefik integration](https://oauth2-proxy.github.io/oauth2-proxy/configuration/integrations/traefik)
- Relevant flags, all from [oauth2-proxy config overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/):
  - `--reverse-proxy`: also set `--trusted-proxy-ip`, "otherwise all source IPs are trusted".
  - `--cookie-domain`: e.g. `.example.com`, for SSO across subdomains.
  - `--whitelist-domain`: allowed post-login redirect targets.
  - `--email-domain`, `--allowed-group`, `--set-xauthrequest`, `--skip-auth-route`, `--api-route`, `--skip-jwt-bearer-tokens` and `--extra-jwt-issuers`.
  - `--ping-path` (default `/ping`) and `--ready-path` (default `/ready`).
- Practitioner example of a chained `oauth` middleware (errors + forwardAuth) in a Traefik file provider, attached with `...middlewares=oauth@file`. — [joeeey.com: Self-hosting SSO with Traefik, Part 2](https://joeeey.com/blog/selfhosting-sso-with-traefik-oauth2-proxy-part-2/)

**Authentik (Coolify's documented forward-auth)**
- Coolify's "Protect with Authentik" guide:
  - In Authentik: create a proxy provider in forward-auth mode, set the cookie domain to the parent domain, and make sure Authentik and the protected app share a Docker network that Traefik can reach.
  - In Coolify: add a Dynamic Configuration with `forwardAuth.address: http://authentik-server:9000/outpost.goauthentik.io/auth/traefik`, `trustForwardHeader: true`, and `authResponseHeaders` X-authentik-username, -groups, -entitlements and -email.
  - Attach it as `authentik-forward-auth@file`.
  - — [Coolify: Protect with Authentik](https://coolify.io/docs/core/networking/proxy/traefik/protect-services-with-authentik)
- Gotchas:
  - The address must use the real container name on the shared network, e.g. `authentik-server-<coolify-uuid>`.
  - An older Coolify Authentik template did not expose the port.
  - A blank page or 400 after login was fixed by setting the outpost's `authentik_host`.
  - — [Coolify issue #5563](https://github.com/coollabsio/coolify/issues/5563); [iltc.io blog](https://blog.iltc.io/2025-01-28-authentik-forward-auth-middleware-for-coolify/); [Coolify discussion #4677](https://github.com/coollabsio/coolify/discussions/4677)
- Authentik federates to Entra through an "Entra ID OAuth Source":
  - Entra redirect URI: `https://<authentik>/source/oauth/callback/<slug>/`.
  - Group sync creates every group the user belongs to at each login, which can slow logins in tenants with many groups.
  - SCIM can pre-provision users and groups.
  - — [authentik: Entra ID OAuth source](https://docs.goauthentik.io/users-sources/sources/social-logins/entra-id/oauth/)

**Pomerium**
- Pomerium uses `idp_provider: 'azure'` for Entra (the key name kept after the rebrand), with `idp_provider_url: https://login.microsoftonline.com/<tenant>/v2.0`, a client ID and a secret. For groups in open-source Pomerium, add a groups claim of type Group ID and match on `claim/groups`; the claim holds group IDs, not names. — [Pomerium: Microsoft Entra ID](https://www.pomerium.com/docs/integrations/user-identity/azure)
- Pomerium positions itself as an alternative to Entra App Proxy that keeps Entra as the IdP. — [Pomerium vs Entra App Proxy](https://www.pomerium.com/comparisons/entra-id-app-proxy)

**Authelia**
- Authelia is an OIDC Provider only: "We do not currently operate as an OpenID Connect 1.0 Relying Party". The relying-party role is on the roadmap as "Planning". So Entra cannot be its upstream login. — [Authelia OIDC Provider docs](https://www.authelia.com/configuration/identity-providers/openid-connect/provider/); [Authelia roadmap: OIDC RP](https://www.authelia.com/roadmap/planning/openid-connect-1.0-relying-party/)
- Maintainer's workaround for Entra was to use an LDAP auth backend. — [Authelia discussion #7667](https://github.com/authelia/authelia/discussions/7667)

**traefik-forward-auth**
- Upstream thomseddon/traefik-forward-auth has OIDC support since v2.1.0. The last release is v2.2.0, roughly 6 years old. A fork (rromenskyi) says upstream "no longer publishes releases or images". — [thomseddon releases](https://github.com/thomseddon/traefik-forward-auth/releases); [rromenskyi fork](https://github.com/rromenskyi/traefik-forward-auth)

### Inferences
- **Concrete Coolify shape for oauth2-proxy:**
  1. Deploy oauth2-proxy as a Coolify Docker Compose service on the same host, with its own domain such as `auth.example.com` and `--cookie-domain=.example.com`.
  2. Add a Dynamic Configuration file defining the forwardAuth middleware, plus an errors middleware if you use pattern (a), addressed by container name on the `coolify` network.
  3. Attach the middleware with `<mw>@file`: for standard apps by adding it to the router middlewares label (manual mode), for Compose apps with `coolify.traefik.middlewares`.
  4. Each protected host also needs `/oauth2/*` routed to oauth2-proxy. This can be one extra router in the same dynamic file with ``Host(`app.example.com`) && PathPrefix(`/oauth2/`)``. Alternatively, use pattern (b) with a single `auth.example.com` host and the shared cookie domain.
- **Choosing a tool:**
  - oauth2-proxy is the best fit when Entra is the only IdP and the need is "valid tenant user in group X".
  - Authentik or Keycloak make sense when you also need non-Entra users, per-app policy UI, or app-facing OIDC/SAML re-issuance. The cost is running an extra stateful IdP (Postgres, Redis/worker) on the same host.
  - Pomerium is strong on per-route policy but its native mode is to be the reverse proxy itself. That overlaps with Coolify's Traefik, so it fits less naturally here than as a forwardAuth target.
- Because forwardAuth runs at Traefik, it gates only traffic that goes through Traefik. Any port a Compose service publishes directly on the host (`ports:`) bypasses it. Apps should be exposed only via Traefik.

### Gaps
- No primary source found for **Keycloak brokering to Entra** in Coolify specifically. Keycloak supports Entra as an OIDC identity-provider broker, but no doc was fetched in this session. Note that oauth2-proxy's `keycloak` provider is also marked deprecated in favour of `keycloak-oidc` ([oauth2-proxy providers index](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/)).
- No Coolify doc page has a ready-made oauth2-proxy example. The Coolify docs cover Authentik only.
- Could not confirm whether Coolify's `coolify.traefik.middlewares` shorthand accepts a comma-separated list.
- Caddy (Coolify's alternative proxy) `forward_auth` wiring was not researched.

---

## 2. Microsoft Entra Application Proxy / Entra Private Access (Global Secure Access): requirements, licensing, fit for a Linux Docker host

### Takeaway
Both use the same **Microsoft Entra private network connector, which runs only on Windows Server** with outbound-only connectivity. A Linux-only Coolify host would need an extra Windows VM on a network that can reach it. App Proxy needs Entra ID P1/P2. Private Access is $5 per user per month on top of P1, or part of the Entra Suite.

### Cited Findings
- App Proxy and Private Access share one connector, the "Microsoft Entra private network connector". The App Proxy tutorial says to "Install and verify the connector on your Windows server". — [MS Learn: Add on-prem app to App Proxy](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)
- Connectors must be installed on Windows Server. The minimum connector version for Private Access is 1.5.3417.0. From 1.5.3437.0, .NET 4.7.1+ is required. — [MS Learn: Configure connectors for Private Access](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-connectors)
- The connector reaches `*.msappproxy.net` and `*.servicebus.windows.net` outbound through chained CNAMEs, and there is "no fixed list" of DNS records to allow. — [MS Learn: App Proxy tutorial](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)
- App Proxy prerequisites: Entra ID P1 or P2. Pre-Authentication is either "Microsoft Entra ID" (the recommended default, which enables Conditional Access and MFA) or "Passthrough" (no Entra auth). Custom domains require uploading your own certificate. WebSockets need connector version 1.5.612.0 or later. — [MS Learn: App Proxy tutorial](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)
- From 30 June 2026, newly created App Proxy apps no longer get automatic admin consent for `User.Read`. Admins must grant it explicitly. — [MS Learn: App Proxy tutorial](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)
- Private Access supports any TCP/UDP protocol, including SSH to Linux servers, but users need the Global Secure Access client. Linux client support was "to follow" as of the 2024 announcement. Remote-network (IPsec) connectivity does not carry Private Access traffic. — [MS Tech Community: Private Access benefits](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/explore-the-key-benefits-of-microsoft-entra-private-access/3905449); [GSA known limitations](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/global-secure-access/reference-current-known-limitations.md)
- Licensing:
  - Private Access is $5 per user per month and requires Entra ID P1 or P2.
  - Entra Suite is $12 per user per month, also requires P1, and bundles Private Access, Internet Access, ID Governance, ID Protection and Verified ID.
  - M365 E7 (GA May 2026) is said to include Entra Suite.
  - Sources disagree on P1 list price ($6 vs $7) and on Suite pricing for P2/E5 customers.
  - — [zerotrustcost.com](https://zerotrustcost.com/microsoft-entra-pricing); [aguidetocloud.com: Entra Suite](https://www.aguidetocloud.com/licensing/entra-suite/); [MS Q&A: Private Access licensing](https://learn.microsoft.com/en-us/answers/questions/2284200/clarification-on-licensing-for-microsoft-entra-pri) (third-party price figures; verify against Microsoft's pricing page)

### Inferences
- **Fit for a single Linux Coolify host is poor.** You need a separate Windows Server VM (ideally two, for HA) with network reach to the Coolify host. App Proxy publishes HTTP(S) apps on `*.msappproxy.net` or a custom domain with an uploaded certificate. That bypasses Coolify's domain and ACME handling, and the app's Coolify domain becomes internal-only.
- The upside is real: no inbound ports at all, and Entra Conditional Access is enforced natively at Microsoft's edge.
- App Proxy (browser apps, P1) is the relevant product for "SSO in front of a web app". Private Access is ZTNA for users with the GSA client, which suits admin access (SSH, the Coolify UI) more than public-facing apps.

### Gaps
- No evidence found of a Linux or containerised private network connector as of October 2026.
- Not verified whether App Proxy's free-tier allowance changed. Microsoft's docs list P1/P2 as the prerequisite.

---

## 3. Cloudflare Access / Zero Trust with Entra ID plus Cloudflare Tunnel

### Takeaway
Cloudflare Tunnel (cloudflared, deployable as a Coolify resource) plus a Cloudflare Access application with Entra as the IdP gives Entra pre-auth with **no inbound ports**. It is the closest no-Windows equivalent of App Proxy. The cost is that all traffic and TLS terminate at Cloudflare, and per-path bypasses need separate Access applications.

### Cited Findings
- Entra app registration for Cloudflare:
  - Redirect URI `https://<team-name>.cloudflareaccess.com/cdn-cgi/access/callback`.
  - Client secret.
  - Delegated Graph permissions: email, offline_access, openid, profile, User.Read, Directory.Read.All, GroupMember.Read.All.
  - In Cloudflare: Zero Trust > Integrations > Identity providers, with Application ID, secret and Directory ID. Options include PKCE and Support Groups.
  - — [MS Learn: Cloudflare integration](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/cloudflare-integration); [Cloudflare learning path: configure IdP](https://developers.cloudflare.com/learning-paths/secure-internet-traffic/initial-setup/configure-idp/)
- Restricting users: assign a group to the enterprise app and set **Assignment required = Yes**. To skip the IdP picker, set the Access app to Entra only with "skip identity provider selection". — [theDXT: Cloudflare Access IdP with Entra ID](https://thedxt.ca/2024/04/cloudflare-access-idp-with-entra-id/)
- Entra Conditional Access can be enforced from Cloudflare Access: create an authentication context, enable "Azure AD Policy Sync", and use the "Azure AD - Auth context" selector in the Access policy. — [Cloudflare: Entra ID Conditional Access tutorial](https://developers.cloudflare.com/cloudflare-one/tutorials/entra-id-conditional-access/); [MS Learn: Cloudflare CA tutorial](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/cloudflare-conditional-access-policies)
- Coolify's documented Tunnel modes are "All Resources" (recommended), Single Resource and Server SSH.
  - Deploy a Cloudflared resource in Coolify with the tunnel token.
  - Cloudflare terminates HTTPS and talks HTTP to Coolify's proxy, unless you follow the Full TLS guide.
  - Wildcard routing requires a manual `*` CNAME to `<tunnel-id>.cfargotunnel.com`.
  - — [Coolify: Tunnels, All resources](https://coolify.io/docs/integrations/cloudflare/tunnels/all-resource); [Coolify: Full TLS](https://coolify.io/docs/knowledge-base/cloudflare/tunnels/full-tls)
- A policy cannot be scoped to a path. To exempt a path, create a second, more specific Access application (e.g. `app.example.com/webhooks/...`) with a **Bypass** policy; the most specific app wins. **Service Auth** policies with service tokens (`CF-Access-Client-Id` / `CF-Access-Client-Secret` headers) cover machine callers you control. — [zaengle: bypass specific URLs](https://zaengle.com/blog/the-key-to-letting-specific-urls-bypass-cloudflare-access); [Cloudflare Access policies](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/); [adam-rms PR #1030 (Coolify deploy webhook via service token)](https://github.com/adam-rms/adam-rms/pull/1030)

### Inferences
- With a tunnel, the host should close inbound 80/443 at the firewall, otherwise Access can be bypassed by hitting the origin IP directly. The app or Traefik should ideally also validate Cloudflare's Access JWT as defence in depth.
- Coolify's own Let's Encrypt flow becomes unnecessary or awkward under "All Resources" HTTP mode. Callback URLs in apps that build absolute URLs from the scheme may break unless Full TLS is used.

### Gaps
- Did not fetch Cloudflare's page on validating the `Cf-Access-Jwt-Assertion` header or JWT at the origin. Confirm the exact current header and cookie names before writing guidance.
- Cloudflare Zero Trust free-tier seat limits and pricing were not verified in this session.

---

## 4. App-native OIDC vs proxy-level gating

### Takeaway
Proxy-level pre-auth means unauthenticated requests never reach app code, which shrinks the attack surface for pre-auth bugs in the app. App-native OIDC gives correct per-user identity and roles inside the app. For internal tools the strongest setup is both: proxy gate plus app OIDC, or the app trusting identity headers only from the proxy. Microsoft explicitly warns that apps with local logins can bypass SSO.

### Cited Findings
- App Proxy's "Microsoft Entra ID" pre-authentication is the recommended default because it enables Conditional Access and MFA before traffic reaches the app. "Passthrough" leaves authentication to the backend. — [MS Learn: App Proxy tutorial](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)
- Microsoft: apps with local accounts or backup auth methods let users "retain access ... even after they are no longer assigned" and let attackers try to compromise the app "without appearing in the Microsoft Entra ID logs". Disable local login and fallback methods where possible. — [MS Learn: Manage access to apps](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/what-is-access-management)
- Forward-auth proxies can pass identity to the app as response headers: Authentik's `X-authentik-*`, oauth2-proxy's `X-Auth-Request-*` via `--set-xauthrequest`, and `Authorization` or access token headers via `authResponseHeaders`. — [Coolify: Protect with Authentik](https://coolify.io/docs/core/networking/proxy/traefik/protect-services-with-authentik); [oauth2-proxy config overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/); [oauth2-proxy Traefik integration](https://oauth2-proxy.github.io/oauth2-proxy/configuration/integrations/traefik)
- Entra handles authentication; authorization is the app's responsibility under the shared responsibility model. Apps that grant access on any valid token are the vulnerable class. — [Tenable IoE: multi-tenant authentication](https://www.tenable.com/indicators/ioe/entra/APPLICATION-ALLOWING-MULTI-TENANT-AUTHENTICATION)

### Inferences
- **Header-trust risk:** if an app trusts `X-Auth-Request-User` or similar, it must be reachable only through Traefik with the middleware attached. Traefik `authResponseHeaders` overwrites conflicting client-sent headers, per the Traefik docs ("overwriting any that conflict"). Never publish the container port directly.
- **Proxy gating breaks some clients:**
  - Native mobile apps.
  - CLI tools.
  - Apps that do their own OAuth callbacks.
  - Background fetches after the session cookie expires. With oauth2-proxy pattern (a), XHR requests get 302s to the login page.
  - Use `--api-route` or the no-redirect middleware so APIs get 401 instead.
- **Session lifetime:** with a proxy, session lifetime is governed by the proxy cookie (e.g. oauth2-proxy `cookie_expire`/`cookie_refresh`), not by Entra token lifetime. Conditional Access sign-in frequency applies only when the proxy re-authenticates against Entra.

### Gaps
- No quantitative source on the attack-surface reduction from pre-auth. The argument is architectural.

---

## 5. Entra app registration specifics

### Takeaway
Use **single-tenant** ("Accounts in this organizational directory only") for an internal gate, set **Assignment required = Yes** on the enterprise app, and assign a security group (group assignment needs P1/P2; nested groups are not honoured). Add a groups claim of type Group ID for proxy-side group checks. Multi-tenant registrations accept tokens from any tenant unless the proxy restricts tenants, which is the BingBang class of bug.

### Cited Findings
- **Account types:** single-tenant, multi-tenant, multi-tenant plus personal Microsoft accounts, and personal accounts only. For multi-tenant, oauth2-proxy needs issuer `.../common/v2.0` and `insecure_oidc_skip_issuer_verification=true`. If `entra_id_allowed_tenants` is unset, "all tenants are allowed". `entra_id_allowed_tenants` is redundant for single-tenant apps. — [oauth2-proxy Entra ID docs](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/ms_entra_id/)
- **Multi-tenant misconfiguration risk:** Wiz's BingBang research (2023) found about 25% of scanned multi-tenant apps vulnerable, because any Azure tenant can issue tokens for a multi-tenant app and the app must validate tenant and user itself. Microsoft MSRC published guidance on multi-tenant authorization. — [Wiz: BingBang](https://www.wiz.io/blog/azure-active-directory-bing-misconfiguration); [MSRC guidance](https://www.microsoft.com/en-us/msrc/blog/2023/03/guidance-on-potential-misconfiguration-of-authorization-of-multi-tenant-applications-that-use-azure-ad)
- A 2025 follow-up (Eye Security, "Abusing Entra OAuth...") showed the issue recurring. A former Microsoft PM commented that "check iss or tid" oversimplifies the real guidance. — [HN discussion](https://news.ycombinator.com/item?id=44850681)
- **Assignment required:**
  - When required, only directly assigned users or members of an assigned group can sign in.
  - When not required, unassigned users can still sign in (SP-initiated or via the User Access URL).
  - Apps that require assignment cannot get user consent, so grant tenant-wide admin consent.
  - If the toggle is missing, set `appRoleAssignmentRequired` on the service principal.
  - — [MS Learn: Manage access to apps](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/what-is-access-management)
- Group-based assignment requires Entra ID P1 or P2, and "Nested group memberships aren't currently supported". Free-tier tenants can assign individual users only. — [MS Learn: Assign users and groups](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/assign-user-or-group-access-portal)
- **Groups claim:**
  - Enable it in Token configuration, e.g. `group_membership_claims = ["SecurityGroup"]`. It then appears in the ID token with just the `openid` scope.
  - It is capped at 200 groups; beyond that is "overage". oauth2-proxy then calls Graph `transitiveMemberOf` and needs delegated `User.Read` (scope `openid User.Read`, or admin consent).
  - "Without proper scope, user with 200+ groups will authenticate with 0 groups."
  - `allowed_groups` takes group object IDs.
  - — [oauth2-proxy Entra ID docs](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/ms_entra_id/)
- Pomerium and the KubeRocketCI guide likewise advise a Group ID type groups claim; claims hold IDs, not names. — [Pomerium: Entra](https://www.pomerium.com/docs/integrations/user-identity/azure); [KubeRocketCI: oauth2-proxy + Entra](https://docs.kuberocketci.io/docs/operator-guide/microsoft-entra/oauth2-proxy-authentication)
- **Redirect URIs per tool:**
  - oauth2-proxy: `https://<host>/oauth2/callback`. This is the conventional default. The callback path was not re-verified in a fetched page, but it is consistent with the routing of `/oauth2/` on each host.
  - Authentik: `https://<authentik>/source/oauth/callback/<slug>/`.
  - Cloudflare: `https://<team>.cloudflareaccess.com/cdn-cgi/access/callback`.
  - — [authentik Entra source](https://docs.goauthentik.io/users-sources/sources/social-logins/entra-id/oauth/); [MS Learn: Cloudflare integration](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/cloudflare-integration)
- **Token lifetimes:**
  - Access and ID tokens default to a random 60–90 minutes (75 on average).
  - `AccessTokenLifetime` is configurable from 10 minutes to 23h59m.
  - Refresh and session token lifetimes have not been configurable since January 2021. The refresh token default is 90 days, or 24 hours for SPAs.
  - Browser session length is governed by Conditional Access sign-in frequency and persistent browser session. Effective SIF prompts can come up to SIF plus 60–90 minutes apart.
  - — [MS Learn: Configurable token lifetimes](https://learn.microsoft.com/en-us/entra/identity-platform/configurable-token-lifetimes); [modern42: CTL, SIF, CAE](https://www.modern42.com/blog/entra-id-token-lifetime-controls-cae-sign-in-frequency)
- **Deprecation (Azure AD Graph):**
  - From 31 August 2024, new apps got 403 from `graph.windows.net`.
  - Blocking of existing apps began 1 February 2025.
  - Final retirement for apps with extended access was early September 2025.
  - Use Microsoft Graph (`graph.microsoft.com`).
  - — [MS Tech Community: Azure AD Graph retirement update](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/important-update-azure-ad-graph-retirement/4364990); [Petri](https://petri.com/microsoft-retire-azure-ad-graph-apis/)
- Other items to check for drift:
  - oauth2-proxy `azure` provider: deprecated (v7.8.0). Its `--resource` and `--azure-tenant` flags are the old style.
  - Pomerium still names the provider `azure`.
  - The Cloudflare UI still says "Azure AD Policy Sync".
  - — sources above

### Inferences
- **Minimum hardening checklist for an internal gate:**
  - Single-tenant registration.
  - Assignment required = Yes, with one security group assigned. On a tenant without P1, assign individual users.
  - Proxy-side `allowed_groups` set to that group's object ID, as defence in depth.
  - Groups claim of type Group ID, with `openid User.Read` or admin consent for overage.
  - A client secret with a short expiry and a rotation reminder. oauth2-proxy's `client-secret-file` can reload a rotated secret ([oauth2-proxy Traefik integration](https://oauth2-proxy.github.io/oauth2-proxy/configuration/integrations/traefik)).
  - A Conditional Access policy targeting the enterprise app (needs P1) for MFA or compliant-device rules.
- **Generic OIDC provider pitfall:** using oauth2-proxy's generic `oidc` provider with `email_domains="*"` and a **multi-tenant** registration admits any Entra user from any tenant. That is the "any Microsoft account" risk. Single-tenant plus assignment required closes it on the Entra side.

### Gaps
- Exact Microsoft Learn wording on redirect URI rules (HTTPS required except localhost; wildcard not allowed) was not fetched. This is consistent with general knowledge but not cited here.

---

## 6. Handling non-browser traffic (APIs, webhooks, mobile clients, health checks)

### Takeaway
Bypass per **narrow path plus method**, and make each bypassed endpoint authenticate itself (HMAC signature, bearer JWT, service token). Do not bypass whole hosts.
- Coolify's own GitHub App webhook (`/webhooks/source/github/events` on the Coolify dashboard domain) must stay internet-reachable, or auto and preview deploys break.
- Health checks should hit the container directly on the Docker network, or oauth2-proxy's `/ping`, not the gated public route.

### Cited Findings
- **Coolify GitHub App webhook:**
  - The URL is `https://<coolify-domain>/webhooks/source/github/events`.
  - "Repository access can work while automatic and preview deployments fail if GitHub cannot reach this endpoint".
  - A custom endpoint option exists for tunnels.
  - Manual per-repo webhooks use `/webhooks/source/github/events/manual`.
  - — [Coolify: Set up a GitHub App](https://coolify.io/docs/applications/sources/github/app); [Coolify: Manual webhooks](https://coolify.io/docs/applications/deployments/manual-webhooks)
- **Webhooks with the dashboard behind a VPN:** a June 2026 discussion reports that putting the Coolify dashboard behind a VPN broke webhooks. The workaround was a Traefik dynamic router matching ``Host(...) && PathPrefix(`/webhooks/source/github/events`)`` to `http://coolify:8080`; the author flags it as unvetted. — [Coolify discussion #10793](https://github.com/coollabsio/coolify/discussions/10793)
- **GitHub webhook verification:**
  - Verify `X-Hub-Signature-256` (`sha256=` HMAC-SHA256 of the payload with the webhook secret) using a constant-time compare. "Never use a plain `==` operator".
  - The header is absent if no secret is set.
  - Proxies must not alter the payload.
  - — [GitHub Docs: Validating webhook deliveries](https://docs.github.com/en/webhooks/using-webhooks/validating-webhook-deliveries)
- **oauth2-proxy bypass and API options:**
  - `--skip-auth-route` takes `method=path_regex`. It matches on the decoded path, and "ambiguous paths never get an exemption".
  - `--skip-auth-preflight` exempts OPTIONS (CORS).
  - `--api-route` returns 401 instead of a login redirect.
  - `--skip-jwt-bearer-tokens` plus `--extra-jwt-issuers=issuer=audience` accept verified Entra bearer tokens, for daemons or SPAs/mobile apps using MSAL with the token audience set to the client ID or extra audience.
  - — [oauth2-proxy config overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/)
- **oauth2-proxy health endpoints:** `/ping` (basic) and `/ready` (deep), plus `--ping-user-agent` and `--silence-ping-logging`. — [oauth2-proxy config overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/)
- **Cloudflare Access:**
  - Use a Bypass app on the specific path for third-party webhooks, with signature checks in the app.
  - Use Service Auth with service tokens for your own CI and scripts. Example: a GitHub Actions call to a Coolify deploy webhook.
  - There is also a proxy project that injects the service token for selected paths only.
  - — [zaengle](https://zaengle.com/blog/the-key-to-letting-specific-urls-bypass-cloudflare-access); [adam-rms PR #1030](https://github.com/adam-rms/adam-rms/pull/1030); [cloudflare-access-webhook-redirect](https://github.com/TimSchoenle/cloudflare-access-webhook-redirect); [cloudflare/claude-managed-agents securing-access.md](https://github.com/cloudflare/claude-managed-agents/blob/main/docs/securing-access.md)
- **Entra App Proxy:** a published internal URL can be a path, so different paths can be different apps with different access rules. A Passthrough app on the webhook path is the App Proxy analogue. — [MS Learn: App Proxy tutorial](https://learn.microsoft.com/en-us/entra/identity/app-proxy/application-proxy-add-on-premises-application)

### Inferences
- **Traefik-native bypass on Coolify:** add a second router for the same host with a narrower rule, e.g. ``Host(`app.example.com`) && PathPrefix(`/api/webhooks/`) && Method(`POST`)``, a higher `priority`, and no auth middleware. Optionally add an `ipAllowList` middleware (GitHub publishes hook IP ranges via its meta API; not verified in this session) and a rateLimit. This keeps the bypass in Traefik config rather than in oauth2-proxy regexes.
  - Either approach works. Pick one place and document it.
  - Traefik router rule length sets default priority, so an explicit `priority` is safer.
- **Coolify's own dashboard:**
  - If the dashboard is put behind Entra forward-auth, exempt `/webhooks/*` for Git providers.
  - Also exempt any Coolify API or MCP endpoints used by automation. Those are bearer-token authenticated by Coolify; route them on a separate path or host, or gate them with an IP allowlist instead of SSO.
  - Coolify's realtime/websocket endpoints may also need handling. Not verified.
- **Container healthchecks:** Coolify runs Docker healthchecks inside the container, so they are unaffected by Traefik middlewares. Only external uptime monitors hitting the public URL need a bypass. Give them a dedicated `/healthz` route that returns no data, or a service-token or IP-allowlisted route.
- **Mobile and native clients:** cookie-based forward auth does not work for them. Options:
  - oauth2-proxy `--skip-jwt-bearer-tokens`, with the client getting an Entra token via MSAL.
  - A separate API host gated by the app's own JWT validation.
  - Cloudflare Access service tokens or mTLS for device fleets.

### Gaps
- Not verified: GitHub meta API `hooks` IP ranges, and whether Coolify's newer versions expose a built-in way to keep `/webhooks/*` public when the dashboard is gated.
- Not verified: how Traefik's forwardAuth interacts with websocket upgrades through oauth2-proxy (generally works because the cookie is sent on upgrade, but no source fetched).
