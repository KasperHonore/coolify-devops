# Entra ID security controls for an SSO-gated public web app

Scope: what Microsoft Entra ID actually guarantees when it gates a publicly reachable web app (typically through a reverse proxy such as oauth2-proxy acting as an OIDC client), which Entra features harden it, at which licence tier, and where identity protection stops. Researched 2026-10-20. Microsoft Learn pages cited carry `updated_at` dates in 2026 unless noted.

## 1. Conditional Access controls and licensing (Free / Security Defaults vs P1 vs P2)

### Takeaway
Security Defaults (free) give tenant-wide MFA (Authenticator push with number matching or TOTP), block legacy auth and, since July 2026 for new tenants, block device code flow, but they cannot be scoped to an app or strengthened. Anything app-specific (require MFA for this app, phishing-resistant authentication strength, compliant/joined device, named locations, auth-flow blocking, token protection) needs Conditional Access, i.e. Entra ID P1. Sign-in risk and user risk policies (Identity Protection) need P2. Token Protection and CAE do not cover a third-party OIDC app behind a reverse proxy.

### Cited Findings
**Security Defaults (free)**
- Security defaults enforce: all users register for MFA, admins always do MFA, users do MFA "when necessary" (Microsoft decides based on location, device, role, task), legacy auth protocols blocked, device code flow blocked, MFA for Azure Resource Manager access (portal, CLI, PowerShell) — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults) (updated 2026-10-16)
- "Starting July 1, 2026, all new Microsoft Entra tenants block device code flow as part of security defaults." — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- Under Security Defaults, users "are prompted for another authentication whenever necessary" and Microsoft decides when; it "protects all registered applications, including SaaS applications". It is on/off only, no customization. Required licence: none. Conditional Access: at least P1 — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- Security defaults methods: Microsoft Authenticator notifications (registration via notification only), Authenticator codes, or any OATH TOTP app. No phishing-resistant requirement — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- The 14-day MFA registration grace period was removed on July 29, 2024; new tenants have a 24-hour grace before enforcement — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- B2B guests are treated the same as org users under security defaults — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- Security defaults must be disabled to use Conditional Access; Microsoft-managed CA policies replicate the same protections (block legacy auth, MFA for admins, MFA for Azure management, MFA for all users) — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)

**Authentication strengths (P1)**
- Conditional Access "Require authentication strength" grant control; three built-in strengths: MFA, Passwordless MFA, Phishing-resistant MFA. Custom strengths possible — [Microsoft Learn: Authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths)
- The phishing-resistant strength accepts only FIDO2 security key (passkeys), Windows Hello for Business / platform credential, and multifactor certificate-based authentication. Authenticator phone sign-in is passwordless but not phishing-resistant — [Microsoft Learn: Authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths) (summary via search; also [modernendpoint.tech analysis](https://www.modernendpoint.tech/conditional-access-authentication-strengths-what-the-policy-accepts-and-where-the-guarantees-end/))
- Licence: P1 (or Microsoft 365 Business Premium) suffices for authentication strengths; one vendor blog claims P2 is needed, which contradicts Microsoft docs and other sources — [Microsoft Learn: Authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths); contradicted by [Adaptive Security blog](https://www.adaptivesecurity.com/blog/phishing-resistant-mfa-guide) (treat the P2 claim as wrong)
- CA is evaluated after first-factor authentication, so with phishing-resistant strength a user can still enter a password before being required to use a phishing-resistant method — [Microsoft Learn: Authentication strengths](https://learn.microsoft.com/en-us/entra/identity/authentication/concept-authentication-strengths) (via search summary)
- A dedicated CA template exists for applying authentication strength to external/guest users — [Microsoft Learn: Authentication strength for external users](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-guests-mfa-strength)

**Device and flow conditions (P1)**
- Device-based grant controls (require compliant device / hybrid-joined) act before a token is issued, so they block token issuance to untrusted endpoints such as AiTM proxies — [CloudCapsule: Token Protection limitations](https://www.cloudcapsule.io/blog/entra-token-protection-browser-gap/); [Entra Token Protection deployment guide (decryptiondigest)](https://www.decryptiondigest.com/blog/entra-id-conditional-access-token-protection-deployment-guide)
- The CA "Authentication flows" condition can block device code flow and authentication transfer; Microsoft calls device code flow "rarely used by customers, but frequently used by attackers"; a Microsoft-managed policy blocking device code flow exists — [Microsoft Learn: Managed policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/managed-policies); [Jeffrey Appel: Storm-2372 device code](https://jeffreyappel.nl/how-to-protect-against-device-code-flow-abuse-storm-2372-attacks-and-block-the-authentication-flow/)
- Sessions that began with device code flow stay "protocol-tracked" on refresh; check "Original transfer method" in sign-in logs — [Jan Bakker: restrict device code flow](https://janbakker.tech/how-to-restrict-device-code-flow-in-entra-id/) (via search summary)

**Named locations / country blocks (P1)**
- CAE only has insight into IP-based named locations; country/region locations and MFA trusted IPs are not enforced continuously ("Microsoft Entra issues a one-hour access token without instant IP enforcement check") — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- Above 5,000 IP ranges in location policies, CAE cannot enforce location change in real time — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)

**Identity Protection risk policies (P2)**
- Sign-in risk and user risk policies (via ID Protection or Conditional Access), Microsoft-managed remediation policies, full risk reports, risk alerts, weekly digest, and the MFA registration policy all require P2 / Entra Suite. Free and P1 get only limited risky-user / risky-sign-in reports (no risk detail) — [Microsoft Learn: ID Protection overview](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection) (updated 2026-02-10)
- Each sign-in gets a real-time sign-in risk level; detections include anonymous IP, password spray, leaked credentials — [Microsoft Learn: ID Protection overview](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- Some detections (impossible travel, new country, anonymous IP activity via Defender for Cloud Apps; suspicious inbox rules; PRT access attempts via Defender for Endpoint) need the matching Defender licence (Microsoft 365 E5 covers them) — [Microsoft Learn: ID Protection overview](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)

**Token Protection (session control)**
- Token Protection ensures only device-bound sign-in session tokens (PRTs) are accepted. Native apps: GA on Windows, iOS/iPadOS, macOS. Browser-based apps: preview only, and only for selected web apps accessing Azure Resource Manager — [Microsoft Learn: Token protection](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection) (updated 2026-08-20)
- Supported resources: Exchange Online, SharePoint Online, Teams; on Windows also AVD and Windows 365. No custom/third-party apps — [Microsoft Learn: Token protection](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-token-protection)
- Licence conflict: some sources say P2, others say Microsoft moved it to P1; the Learn page fetched does not state a licence — [decryptiondigest guide](https://www.decryptiondigest.com/blog/entra-id-conditional-access-token-protection-deployment-guide); [Denis Cooper](https://deniscooper.co.uk/mfa-is-not-enough-how-to-protect-your-tokens/) (unresolved)
- Testing found that even with Token Protection enforced, stolen browser session cookies can be replayed — "no protection against the harvesting and replay pattern used in AiTM attacks" — [CloudCapsule](https://www.cloudcapsule.io/blog/entra-token-protection-browser-gap/)

**Continuous Access Evaluation**
- CAE is based on OpenID CAEP; critical events: user deleted/disabled, password changed/reset, MFA enabled, admin revokes refresh tokens, high user risk. Latency up to 15 minutes; IP location enforcement instant — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation) (updated 2026-09-22)
- Critical event evaluation "doesn't rely on Conditional Access policies so it's available in any tenant" — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- Enforcement happens in "enlightened" resource providers: Exchange, SharePoint, Teams, MS Graph. A third-party app must itself implement CAE-enabled API handling / claim challenges — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- CAE-aware tokens may live up to 28 hours; non-CAE tokens default to 1 hour — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- CA policy / group membership changes can take up to a day to reach resource providers; to apply immediately, revoke sessions (Revoke-MgUserSignInSession or "Revoke Session") — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- CAE does not support guest accounts — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- "Sign-in Frequency is honored with or without CAE" — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- A "Universal CAE" public preview (revocation when a device is deleted/disabled/noncompliant) was reported in October 2026 by a third-party site; not verified on Microsoft Learn — [MSEndpoint, Oct 2026](https://msendpoint.com/article/transforming-enterprise-security-with-microsoft-entra-s-october-2026-updates)

### Inferences
- For a self-hosted app behind oauth2-proxy, the effective Entra controls are the ones evaluated at token issuance: MFA / authentication strength, device compliance, location, risk, auth-flow block. CAE and Token Protection do not reach it, because the app is not a CAE-enlightened resource and Token Protection supports only listed Microsoft resources.
- Free tier (Security Defaults) gives "MFA when Microsoft thinks necessary", not "MFA on every sign-in to this app". P1 is the minimum for a deterministic per-app MFA policy and for phishing-resistant MFA.
- The strongest practical AiTM defence for this setup is P1 CA with the phishing-resistant authentication strength and/or a compliant/joined device requirement scoped to the app's enterprise application.

### Gaps
- Microsoft Learn's current licensing statement for Token Protection was not found on the fetched page; sources conflict (P1 vs P2).
- Exact CA sign-in frequency semantics (e.g. "every time", minimum intervals) for third-party OIDC apps were not fetched; behaviour relative to the proxy's own cookie is covered in section 3.
- Device compliance requires Intune (or a partner MDM); the Intune licence requirement was not separately verified.

## 2. Common attacks on SSO-protected apps and real 2023–2026 incidents

### Takeaway
Plain MFA stops password spraying and, with number matching, most MFA fatigue, but not AiTM proxies (Evilginx, Tycoon 2FA) or device code phishing, which steal session tokens after a real MFA. Phishing-resistant authentication, device requirements, and blocking device code flow address those. Provider-side failures (Storm-0558 key forgery, CVE-2025-55241 actor tokens) bypassed all customer-configured controls, including Conditional Access.

### Cited Findings
**AiTM / Evilginx**
- Evilginx intercepts Microsoft logins and captures credentials, MFA and session cookies; the cookie can be replayed from any device without password or MFA — [Cybersecurity News, 2026](https://cybersecuritynews.com/evilginx-aitm-attack-captures-microsoft-credentials/)
- Storm-1747 / Tycoon 2FA was the most prolific AiTM kit of 2025 (about 62% of phishing attempts Microsoft blocked by mid-2025); a March 2026 Microsoft/Europol takedown seized 300+ domains; operators adapted within weeks, adding device code phishing — [search summary of 2026 reporting; see Jeffrey Appel 2026](https://jeffreyappel.nl/aitm-mfa-phishing-attacks-in-combination-with-new-microsoft-protections-2023-edt/) (figures from secondary sources; not verified against a Microsoft primary)
- Microsoft (Jan 2026) documented a multi-stage AiTM + BEC campaign abusing SharePoint; Defender XDR detects stolen-cookie replay ("Stolen session cookie was used") and attack disruption can revoke sessions — [Microsoft Security blog, 2026-01-21](https://www.microsoft.com/en-us/security/blog/2026/01/21/multistage-aitm-phishing-bec-campaign-abusing-sharepoint/)
- Entra and Microsoft security services reduce damage after theft rather than preventing AiTM; prevention is phishing-resistant auth via authentication strengths (P1) — [Jeffrey Appel 2026 edition](https://jeffreyappel.nl/aitm-mfa-phishing-attacks-in-combination-with-new-microsoft-protections-2023-edt/)
- Token theft techniques in Entra ID overview (Aug 2026) — [Insinuator, part 1 of 4](https://insinuator.net/2026/08/token-theft-in-microsoft-entra-id-part-1-of-4-threat-landscape-and-attack-techniques/)

**MFA fatigue / push bombing**
- Microsoft enforced number matching tenant-wide for all Authenticator push notifications from May 8, 2023; admins cannot disable it — [BleepingComputer](https://www.bleepingcomputer.com/news/microsoft/microsoft-enforces-number-matching-to-fight-mfa-fatigue-attacks/)
- Security defaults sign-ins show the number-match screen "to prevent users from falling for MFA fatigue attacks" — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)

**Device code phishing**
- Attackers trick users into entering a code on microsoft.com/devicelogin (Storm-2372); block via CA authentication flows (P1) or security defaults — [Jeffrey Appel](https://jeffreyappel.nl/how-to-protect-against-device-code-flow-abuse-storm-2372-attacks-and-block-the-authentication-flow/); [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- The March 2026 "EvilTokens" campaign (Huntress) used device code phishing across 340+ organisations, then registered a device to obtain a PRT — [search summary citing Huntress; see Insinuator series](https://insinuator.net/2026/08/token-theft-in-microsoft-entra-id-part-1-of-4-threat-landscape-and-attack-techniques/) (secondary; Huntress primary not fetched)

**Password spraying + OAuth abuse: Midnight Blizzard (Nov 2023 – Jan 2024)**
- Password spray compromised a legacy, non-production test tenant account without MFA; low-volume spray to evade detection — [Microsoft guidance for responders (archived PDF)](https://www.breaches.cloud/incidents/o365-2024/Guidance_for_responders_on_nation-state_attack.pdf)
- Actor then compromised a legacy test OAuth app with elevated access (full_access_as_app on Exchange Online), created malicious OAuth apps, created a user to grant consent, and read leadership/security/legal mailboxes; OAuth misuse "enables threat actors to maintain access ... even if they lose access to the initially compromised account" — [Microsoft guidance for responders](https://www.breaches.cloud/incidents/o365-2024/Guidance_for_responders_on_nation-state_attack.pdf); [Jeffrey Appel](https://jeffreyappel.nl/pivot-via-oauth-applications-across-tenants-and-what-to-for-protection-with-microsoft-technology-midnight-blizzard/)
- Detected Jan 12, disclosed Jan 19, 2024; March 2024 update said source code repositories were also accessed — [Dark Reading](https://www.darkreading.com/cyberattacks-data-breaches/microsoft-shares-new-guidance-in-wake-of-midnight-blizzard-cyberattack)

**Consent phishing (illicit OAuth consent)**
- Tenant user consent settings control whether users can grant apps permissions; turning off user consent stops users granting new permissions — [Microsoft Learn: user and admin consent](https://learn.microsoft.com/bs-latn-ba/entra/identity/enterprise-apps/user-admin-consent-overview)
- When an app requires assignment, user consent for it is not allowed — [Microsoft Learn: Restrict app to set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users)

**Token forgery: Storm-0558 (2023)**
- Storm-0558 used an acquired MSA consumer signing key (from 2016, should have been retired) plus a validation flaw to forge tokens for Exchange Online; 22 enterprise orgs and 503 personal accounts — [CSRB report (CISA)](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)
- CSRB (April 2024): breach was preventable; Microsoft still did not know how the key was obtained; the crash-dump explanation was retracted — [CSRB report](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf); [The Hacker News](https://thehackernews.com/2024/04/us-cyber-safety-board-slams-microsoft.html)
- Wiz argued the key could have forged tokens for any app trusting Microsoft's mixed-audience / personal-accounts OpenID v2.0 keys, including customer apps — [Wiz](https://www.wiz.io/blog/storm-0558-compromised-microsoft-key-enables-authentication-of-countless-micr)
- Detection came from a customer's own logs — [CSRB report](https://www.cisa.gov/sites/default/files/2025-03/CSRBReviewOfTheSummer2023MEOIntrusion508.pdf)

**Actor token vulnerability: CVE-2025-55241**
- Undocumented "Actor tokens" requested in an attacker tenant were accepted by the legacy Azure AD Graph API in other tenants, allowing impersonation of any user including Global Admins; bypassed MFA and Conditional Access and left little logging — [Dirk-jan Mollema](https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/)
- Reported 2025-07-14, fixed 2025-07-23, further mitigations 2025-08-06, CVE issued 2025-09-04 (CVSS 10.0 per Microsoft, 9.8 NVD); no customer action required — [Dirk-jan Mollema](https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/); [CloudVulnDB](https://www.cloudvulndb.org/global-admin-entra-id-actor-tokens)

### Inferences
- Threat ranking for a public SSO-gated app: AiTM and device code phishing are the realistic paths around MFA in 2025–2026; password spraying matters mainly for accounts without MFA (test, service, break-glass, excluded accounts).
- Storm-0558 is directly relevant: a self-hosted OIDC client that accepts the "common" endpoint or personal Microsoft accounts trusts more signing keys and more issuers. Restricting to a single tenant and validating `iss`/`tid` narrows exposure to provider key compromise.
- Incidents like CVE-2025-55241 show identity-layer protections can fail at the provider. The app needs its own authorization and defence in depth, not just "is behind SSO".

### Gaps
- No primary Microsoft source fetched for Tycoon 2FA statistics or the EvilTokens campaign; treat figures as secondary.
- Consent phishing is mostly a risk to the tenant's data (Graph scopes), not to a proxy-gated app directly; no source quantified this.

## 3. The reverse proxy session cookie: where Entra stops re-evaluating

### Takeaway
After oauth2-proxy (or similar) issues its own session cookie, Entra is consulted only when the proxy refreshes tokens. With `cookie_refresh` unset (0), Entra disabling, password reset, revocation, risk or CA changes have no effect until `cookie_expire` (default 168h). Short `cookie_refresh` (redeem the refresh token) is the only way Entra's decisions propagate; a stolen proxy cookie is a bearer credential Entra cannot see.

### Cited Findings
- oauth2-proxy `cookie-expire` default `168h0m0s`; `cookie-refresh` "refresh the cookie after this duration; 0 to disable", supported for Azure among others; `session-store-type` default `cookie` (alternative `redis`) — [oauth2-proxy configuration overview (v7.15.x)](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/)
- `--insecure-oidc-skip-issuer-verification` is "currently required for Azure multi-tenant compatibility" (default false) — [oauth2-proxy configuration overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/)
- `email-domain` accepts `*` to "authenticate any email" — [oauth2-proxy configuration overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/)
- Code analysis (v7.15.4): session validation only runs when a refresh is due; with `cookie_refresh` 0, the revocation window is `cookie_expire`; with the cookie store, signing out does not invalidate a copied cookie, and rotating the cookie secret is the only server-side kill — [lucas42/lucos_aithne issue #343](https://github.com/lucas42/lucos_aithne/issues/343); [PR #344](https://github.com/lucas42/lucos_aithne/pull/344) (third-party analysis, reviewed in PR)
- oauth2-proxy can forward expired access tokens to the backend because it skips validation when no refresh is due — [oauth2-proxy issue #1836](https://github.com/oauth2-proxy/oauth2-proxy/issues/1836)
- Cookie session storage cannot lock sessions, so concurrent refreshes can conflict; Redis store recommended with refresh — [oauth2-proxy session storage docs](https://oauth2-proxy.github.io/oauth2-proxy/configuration/session_storage/)
- Session age not reset after refresh (bug report) — [oauth2-proxy issue #3027](https://github.com/oauth2-proxy/oauth2-proxy/issues/3027)
- With Entra, after cookie expiry AJAX calls get 401 and the cross-origin 302 to the IdP is blocked by CORS — [oauth2-proxy issue #3345](https://github.com/oauth2-proxy/oauth2-proxy/issues/3345)
- Entra critical events (disable, password reset, revoke, high user risk) are enforced only by CAE-enlightened resource providers; otherwise the next token refresh is the evaluation point — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)
- Microsoft's own tooling for revocation (Revoke-MgUserSignInSession) revokes refresh tokens — [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation)

### Inferences
- Recommended proxy settings for a P1/P2 tenant: `cookie_refresh` well under an hour (e.g. 15–60 min) so refresh token redemption re-runs CA and fails for disabled/revoked/risky users; `cookie_expire` bounded to a working day or so; Redis session store so a server-side session can be deleted; `email_domains` not `*`; single-tenant issuer (no skip-issuer-verification).
- Even with refresh, the proxy cookie itself is stealable (infostealer malware, XSS on the same domain). Entra's AiTM protections (phishing-resistant MFA) protect the Entra login, not the proxy cookie. Cookie flags (Secure, HttpOnly, SameSite, host-only scope) and a short lifetime are the app-side mitigations.
- CA sign-in frequency applies to Entra's session, not the proxy cookie; it only matters when the proxy goes back to Entra.

### Gaps
- Whether a refresh-token redemption by oauth2-proxy re-evaluates all CA conditions (e.g. location changes, device compliance) for a confidential web client was not confirmed in a Microsoft primary source; general Entra behaviour says refresh is the policy re-evaluation point.
- No authoritative source found on the exact Entra refresh token lifetime defaults for web apps in 2026.

## 4. Logging, monitoring and alerting

### Takeaway
Entra keeps sign-in and audit logs 7 days (Free) or 30 days (P1/P2). For anything longer or for alerting, export via Diagnostic settings to Log Analytics/Sentinel, storage or Event Hub. Export only covers events from setup onward. Full risk reporting and risk alerts need P2. Note that once the proxy cookie is issued, per-request activity does not appear in Entra logs.

### Cited Findings
- Retention: audit and sign-in logs 7 days Free, 30 days P1 and P2; risky sign-ins 7/30/90 days (Free/P1/P2) — [Microsoft Learn: data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention)
- Microsoft pages conflict on P2 risky sign-in retention (90 vs 30 days) — [Decryption Digest log guide](https://www.decryptiondigest.com/blog/entra-id-sign-in-log-retention-siem-export-guide) (secondary, citing the conflict)
- Upgrading does not extend past data; Diagnostic settings export only forwards new events — [Microsoft Learn: data retention](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/reference-reports-data-retention); [etcsec guide](https://etcsec.com/blog/entra-id-logging-retention-diagnostic-settings-siem)
- Diagnostic settings destinations: Log Analytics (Sentinel), storage account, Event Hub — [Microsoft Learn: ID Protection overview](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- Third-party estimate: Log Analytics about $2.76/GB ingest; 5–15 GB/month sign-in logs for 2,000 users (check current pricing) — [Decryption Digest](https://www.decryptiondigest.com/blog/entra-id-sign-in-log-retention-siem-export-guide)
- "Users at risk detected" alerts and weekly digest require P2 — [Microsoft Learn: ID Protection overview](https://learn.microsoft.com/en-us/entra/id-protection/overview-identity-protection)
- Defender XDR alerts for AiTM include "Stolen session cookie was used", "Impossible travel activity", "Activity from infrequent country" — [Microsoft Security blog, 2026-01-21](https://www.microsoft.com/en-us/security/blog/2026/01/21/multistage-aitm-phishing-bec-campaign-abusing-sharepoint/)
- Audit for "Consent to application" events and review OAuth grants — [search summary; Microsoft consent docs](https://learn.microsoft.com/bs-latn-ba/entra/identity/enterprise-apps/user-admin-consent-overview) (practice, not a direct Microsoft quote)

### Inferences
- For a small tenant without P2, the minimum is: export sign-in and audit logs to Log Analytics (or a cheap storage/SIEM), alert on failed-sign-in bursts against the app's enterprise app, sign-ins from unexpected countries, new consent grants, CA policy changes, and app registration redirect URI changes.
- Correlate Entra sign-ins with proxy access logs; only the proxy log shows ongoing session use.

### Gaps
- No primary source fetched on built-in (non-P2) alert rules; Entra Free/P1 have no native alerting beyond Azure Monitor log alerts on exported data.

## 5. Misconfigurations that make an Entra-gated app unsafe

### Takeaway
The common failures are on the app registration and proxy side: any-tenant or personal-account audiences, "Assignment required" left off (every tenant user, and guests, can sign in), wildcard or stale redirect URIs, issuer verification disabled, `email_domains=*`, CA exclusions and legacy auth left open, and long-lived proxy cookies.

### Cited Findings
- Apps are "by default, available to all users of the tenant who authenticate successfully"; set "Assignment required? = Yes" to restrict to assigned users/groups. Supported for SAML, App Proxy, and OAuth/OIDC apps — [Microsoft Learn: Restrict app to set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users) (updated 2026-06-15)
- In a multitenant app, all users in every tenant where the app is provisioned can access it once authenticated — [Microsoft Learn: Restrict app to set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users)
- "If the user is a Global Administrator, user assignment requirement will not be applicable." — [Microsoft Learn: Restrict app to set of users](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users)
- Admin consent applies to every user who can reach the app; it does not limit users. Assignment does — [OneUptime, Aug 2026](https://oneuptime.com/blog/post/2026-08-10-entra-admin-consent-does-not-limit-users/view)
- `AzureADandPersonalMicrosoftAccount` targets the widest set of identities; Microsoft Zero Trust guidance: start with `AzureADMyOrg` unless multi-tenant is needed — [Microsoft Learn: Change supported account types](https://learn.microsoft.com/en-us/entra/identity-platform/howto-modify-supported-accounts); [Microsoft Learn: security best practices for app registration](https://learn.microsoft.com/lt-lt/azure/active-directory/develop/security-best-practices-for-app-registration)
- signInAudience restrictions are not a substitute for validating tenant (`tid`) in app code — [Microsoft Graph: signInAudienceRestrictions](https://learn.microsoft.com/en-us/graph/api/resources/signinaudiencerestrictionsbase?view=graph-rest-beta)
- Avoid wildcard redirect URIs; maintain ownership of all URIs (a lapsed domain can lead to app compromise); keep the list small; HTTPS; separate dev and prod registrations — [Microsoft Learn: Redirect URI best practices](https://learn.microsoft.com/en-us/entra/identity-platform/reply-url); [Microsoft app registration best practices (GitHub)](https://github.com/MicrosoftDocs/entra-docs/blob/main/docs/identity-platform/security-best-practices-for-app-registration.md)
- RFC 9700 (Jan 2025) requires exact string matching of redirect URIs — [search summary; RFC 9700](https://dev.to/ciofea/can-i-use-wildcard-redirect-uris-with-oauth-2a64) (secondary)
- Legacy authentication doesn't support MFA; "most compromising sign-in attempts come from legacy authentication" — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)
- Guests: under security defaults treated like members; CAE does not support guests; authentication strength for guests is a separate CA template — [Microsoft Learn: Security defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults); [Microsoft Learn: CAE](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation); [Microsoft Learn: guest auth strength](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-guests-mfa-strength)
- Midnight Blizzard's entry was an excluded/legacy test account without MFA — [Microsoft guidance for responders](https://www.breaches.cloud/incidents/o365-2024/Guidance_for_responders_on_nation-state_attack.pdf)
- oauth2-proxy: `email-domain=*` authenticates any email; skip-issuer-verification needed for multi-tenant — [oauth2-proxy configuration overview](https://oauth2-proxy.github.io/oauth2-proxy/configuration/overview/)

### Inferences
- Safe baseline for a single-org public app: single-tenant registration (`AzureADMyOrg`), exact HTTPS redirect URI on a domain you control, client secret/cert rotated, "Assignment required" on with a dedicated group, guests excluded unless explicitly assigned, CA policy targeted at the app (MFA or phishing-resistant strength; optionally compliant device; block legacy auth and device code flow), proxy validating the tenant issuer and allowed group, short refresh interval.
- "Assignment required" does not apply to Global Administrators, so the proxy should also enforce an allowed group (`allowed_groups`) rather than rely on assignment alone.

### Gaps
- Did not verify whether Entra still permits wildcard redirect URIs for `AzureADMyOrg` apps via manifest in late 2026 (secondary sources say yes but discouraged).
- No source quantifying how often misconfigured audience/assignment leads to real compromise.
