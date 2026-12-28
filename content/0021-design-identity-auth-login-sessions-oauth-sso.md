---
title: Design Identity & Auth (Login, Sessions, OAuth/SSO)
group: Core System Design
order: 21
---
# Design Identity & Auth (Login, Sessions, OAuth/SSO)

> All scale figures are hypothetical teaching numbers.

## Requirements

Accounts with email/phone + password, social login, MFA (TOTP, WebAuthn/passkeys, SMS as fallback), sessions across devices, OAuth 2.0/OIDC provider for first- and third-party apps, enterprise SSO (SAML/OIDC federation, SCIM provisioning), account recovery, and risk-based step-up (new device, impossible travel). Security is the product: credential stuffing defence, breached-password screening, audit logs.

Targets: login p95 < 500 ms excluding MFA user time; token validation at services local and < 1 ms; revocation of sessions/tokens effective < 60 s; availability 99.99% — auth down means product down. Out of scope: authorisation policy depth (RBAC/ABAC mentioned), KYC identity proofing.

## Capacity estimation, step by step

Assume 500M accounts, 100M DAU, 200M logins/day ≈ 2,300/s average, 10,000/s peak. Password hashing dominates login CPU: Argon2id tuned ~250 ms and 64 MB memory per verification → 10,000/s × 0.25 s = 2,500 cores just hashing at peak, and memory concurrency limits per node. That cost is intentional (slows offline cracking) but must be capacity-planned and protected: rate-limit login attempts before hashing where possible, queue/shedding under credential-stuffing floods so hashing capacity is not a DoS amplifier.

Token validation: APIs see 1M req/s; JWT validation is local signature check (~50 µs) with cached JWKS — no auth-service call per request. Session store: 300M active sessions × 200 B = 60 GB in Redis-class store sharded by user/session id. Refresh token rotations: mobile apps refresh hourly → 100M/day ≈ 1,160/s writes, trivial.

Credential stuffing volume can exceed legitimate logins 10x during attacks; edge rate limiting and bot defence absorb before origin.

## API and data model

```http
POST /v1/login {identifier, password} -> session cookie / {mfa_required, challenge_id}
POST /v1/login/mfa {challenge_id, code}
GET  /oauth2/authorize?client_id&redirect_uri&scope&code_challenge (PKCE)
POST /oauth2/token {grant_type: authorization_code|refresh_token, ...}
GET  /.well-known/jwks.json ; GET /userinfo
POST /v1/sessions/revoke {session_id|all}
```

```sql
users(id, email CITEXT UNIQUE, phone, password_hash, status, created_at)
credentials(user_id, type: password|totp|webauthn|social, secret_ref, metadata)
sessions(id, user_id, device_id, created_at, last_seen, expires_at, revoked_at, ip_hash)
refresh_tokens(token_hash PK, user_id, family_id, expires_at, rotated_from, revoked)
oauth_clients(id, secret_hash, redirect_uris, scopes, type: public|confidential)
federations(org_id, protocol: saml|oidc, idp_metadata, attribute_mapping)
audit_log(actor, action, target, ts, ip, result)  -- append-only
```

Tokens and secrets stored hashed (refresh tokens, client secrets, recovery codes); passwords Argon2id with per-user salt, parameters versioned for upgrades.

## Architecture

```text
Clients -> edge (WAF, bot/rate limits) -> auth service (stateless, autoscaled)
   |- credential verification (Argon2 pool, breached-password check)
   |- risk engine (device, velocity, geo) -> allow / MFA step-up / deny
   |- session service (Redis + DB) ; token service (JWT signing, JWKS)
   |- federation adapters (SAML/OIDC to enterprise IdPs), SCIM endpoints
APIs validate JWT locally; revocation list + short access-token TTL bound staleness
Events -> audit log, security analytics, user notifications (new device login)
```

Signing keys in KMS/HSM, rotated with overlapping JWKS publication; access tokens short-lived (5–15 min), refresh tokens rotating with reuse detection.

## Diagram

```text
[Web/mobile/3P apps] --login, OAuth code+PKCE--> [Edge WAF + rate limits]
        |                                                |
        | session cookie / JWT (5-15 min)                v
        +<------------------------------- [Auth service: risk engine]
                                                 |          |
                          [Argon2id pool] <------+          +--> [MFA: passkey/
                          breached-pw check                      TOTP/SMS]
                                                 |
              [Session store: Redis] <-----------+--> [Token svc: JWKS/KMS]
              [Refresh families + reuse detect]        |
[Enterprise IdP] --SAML 2.0/OIDC + SCIM--> [Federation adapters]
[APIs] --validate JWT locally, cached JWKS--> [Revocation list <60 s]
[All auth events] --------------------------> [Append-only audit log]
```

## Deep dives

**Sessions vs JWTs.** Web: opaque session cookie (HttpOnly, Secure, SameSite) backed by server-side session — instant revocation, device list, "log out everywhere". APIs/mobile: JWT access token + rotating refresh token. Refresh reuse detection: if an old refresh token is presented again, treat as theft — revoke whole token family and force re-login. Token binding to device key (DPoP/mTLS) for high-assurance clients.

**OAuth/OIDC correctness.** Authorization code flow with PKCE for all clients (including confidential), exact redirect URI matching, state + nonce, scopes least-privilege, consent screen for third parties. Implicit flow banned. Client credentials for service-to-service. OIDC ID token for identity, access token for APIs — never use ID token as API credential. Refresh tokens for third parties scoped, revocable per user/app in settings.

**MFA and passkeys.** WebAuthn/passkeys preferred (phishing-resistant, synced via platform), TOTP next, SMS last (SIM-swap risk) with risk checks. Recovery codes single-use hashed. Step-up auth for sensitive actions (change email, payout) even within session: re-authenticate with passkey/MFA, record auth_time in token claims so services can enforce freshness.

**Account recovery and abuse.** Recovery is the weakest door: email/phone OTP with rate limits, cooling-off period for sensitive changes after recovery, notifications to existing devices/contacts. Credential stuffing: per-IP/account/device velocity limits, breached-password corpus check at login and signup (k-anonymity range query), CAPTCHA/step-up on risk, password spraying detection across accounts. Enumeration resistance: identical responses/timing for unknown vs known identifier on login/reset.

**Enterprise SSO.** SAML 2.0 and OIDC federation per organisation, JIT provisioning with attribute mapping, SCIM for lifecycle (deprovisioning must revoke sessions/tokens promptly — the enterprise requirement that actually matters). Domain capture/verification, enforced SSO for org members, IdP-initiated vs SP-initiated flows, signed assertions validation strict (signature, audience, expiry, replay cache).

## Alternates and trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Build (chosen core) | Consumer scale, custom risk/recovery | Security ops burden; easy to get subtly wrong |
| Managed IdP (Auth0/Okta/Cognito) | Speed, enterprise SSO features | Cost at 100M MAU, customisation, lock-in |
| Social-login only | Frictionless consumer | Account recovery, enterprise, platform dependence |

Honest guidance: managed until scale/cost or custom risk justifies building; never roll own crypto/protocols either way.

## Scaling and failure handling

Auth service stateless; hashing pool isolated so login floods cannot starve token/session endpoints. Redis session store failure: existing JWTs keep APIs working until expiry; new logins degrade — multi-AZ replication, failover tested. KMS/signing outage: cached signing capability with strict controls, JWKS already published keeps validation alive. IdP outage for enterprise: cached federation metadata, clear status, break-glass admin accounts with MFA. Attack mode: tighten rate limits, force step-up, shed non-essential auth traffic (signup) before login.

## Deployment — AWS / Google Cloud / Azure

| Layer | AWS | GCP | Azure |
| --- | --- | --- | --- |
| Managed IdP option | Cognito | Identity Platform | Entra ID / External ID |
| Compute | EKS/ECS + ALB + WAF | GKE + Cloud LB + Cloud Armor | AKS + Front Door + WAF |
| Session store | ElastiCache Redis | Memorystore | Azure Managed Redis |
| Keys/secrets | KMS + Secrets Manager | Cloud KMS + Secret Manager | Key Vault |
| Audit/analytics | CloudTrail-style S3 + Athena | Cloud Logging + BigQuery | Log Analytics |

Protocol check: PKCE is defined by IETF RFC 7636 (http://www.rfc-editor.org/info/rfc7636); recheck SAML/OIDC/SCIM profiles against each IdP's current docs.

## Traps

- Fast password hash (SHA-256) or home-grown crypto.
- Long-lived access tokens with no revocation story.
- Refresh tokens not rotating / no reuse detection.
- Redirect URI wildcard matching in OAuth.
- SMS MFA as only second factor for high-value accounts.
- Account enumeration via login/reset responses.
- SCIM deprovisioning not revoking live sessions.

## Follow-ups, with answers

**Passwordless email magic links?** Single-use, short expiry, bound to requesting browser where possible; same recovery-abuse controls; passkeys are the stronger end state.

**Anonymous/guest accounts merging on signup?** Guest identity with upgrade path preserving data; merge conflicts defined per product surface.

**GDPR deletion with audit retention?** Delete/anonymise user data, retain minimal security logs under legal basis with retention limits; tokens/sessions revoked immediately.

**Bot signup farms?** Risk scoring, email/phone verification tiers, velocity limits, delayed privileges for new accounts.

**Session fixation / CSRF?** Rotate session id on login/privilege change; SameSite cookies + CSRF tokens for cookie-authenticated mutations.

## Deep dive — sensitivity, failure drills and operating plan

### Sensitivity: hashing is the tax collector

The stated peak is $10{,}000$ logins/s. With Argon2id at $250\,\mathrm{ms}$ and $64\,\mathrm{MB}$ per verification, that already needs about $2{,}500$ cores and, if those verifications truly run concurrently, roughly $160\,\mathrm{GB}$ of aggregate hashing memory:

$$C_{\text{hash}}=\lambda_{\text{login}}\times 0.25\,\mathrm{s},\qquad M_{\text{hash}}\approx C_{\text{hash}}\times 64\,\mathrm{MB}$$

Triple legitimate logins and the peak becomes $30{,}000$/s, $7{,}500$ cores and about $480\,\mathrm{GB}$; tenfold growth means $100{,}000$/s, $25{,}000$ cores and $1.6\,\mathrm{TB}$ spread across the hashing pool. Sessions move from $300$M records and $60\,\mathrm{GB}$ to $900$M/$180\,\mathrm{GB}$ and then $3$B/$600\,\mathrm{GB}$ before replication and index overhead. Refresh writes rise from about $1{,}160$/s to $3{,}480$/s and $11{,}600$/s, still modest. JWT validation is comparatively cheap: $1$M API requests/s at $50\,\mu\mathrm{s}$ is about $50$ cores, becoming $150$ and $500$ cores at $3\times$ and $10\times$, distributed across API hosts. What breaks first is therefore not token checking but the deliberately expensive password path, particularly because credential stuffing can add ten times legitimate volume. Pre-hash rate limiting, breached-password screening and risk-based challenges must shed attack traffic before it reaches Argon2; otherwise the security control becomes the denial-of-service amplifier. Passkey adoption changes the slope itself, since WebAuthn verification avoids the memory-hard password cost for enrolled users.

### Drill: signing-key compromise during a stuffing wave

Run the drill as two simultaneous faults: a suspected JWT signing-key leak and login attempts rising to five times baseline with a $95\%$ failure rate. Detection combines impossible-travel and token-use anomalies, refresh-token reuse events above baseline by $10\times$, hash-queue p95 wait over $2$ seconds, and login success rate collapsing while MFA completions stay normal. Security incident command rotates signing keys, publishes the new JWKS with overlap only long enough for honest tokens to expire, revokes refresh families for affected cohorts, and forces step-up authentication for sensitive actions. Degradation sheds signup and password-reset traffic before login, tightens per-IP and per-account velocity limits, and may shorten access-token TTL from fifteen minutes to five. Rollback does not mean restoring the suspect key; it means returning rate limits and TTLs to normal after reuse alerts fall to baseline for two hours and revocation propagation is verified under $60$ seconds across regions.

### Rollout and ownership

Introduce stronger Argon2 parameters or passkey prompts by cohort: employees first, then $1\%$ of consumer logins, then enterprise tenants with their administrators notified. Identity engineering owns the auth service and token lifetimes, security owns threat thresholds and key ceremony, support owns recovery scripts, and enterprise customer teams own SCIM and federation changes. Success requires login p95 under $500\,\mathrm{ms}$ excluding user MFA time, lockout and recovery-ticket rates within $10\%$ of baseline, and no increase in account-takeover reports. Abort the cohort expansion if legitimate login failure rises by more than one percentage point, passkey enrolment creates recovery loops, or deprovisioned enterprise users retain sessions beyond sixty seconds.

Factor mix changes cost as much as login count. If SMS remains the fallback for even $10\%$ of $200$M daily logins, that is $20$M messages/day before retries, with per-message fees and SIM-swap exposure dwarfing compute; pushing those users to passkeys or TOTP is a margin decision as well as a security one. Recovery traffic deserves the same capacity planning as login: a major outage or a forced password reset after a breach disclosure can send reset requests to ten times normal within an hour, and the reset path must not become an enumeration or account-takeover oracle under that load. Enterprise federation has its own burst shape — Monday morning, thousands of organisations' identity providers redirecting simultaneously, plus SCIM provisioning batches when a large customer reorganises. Cache federation metadata, bulkhead per-tenant concurrency so one broken IdP cannot exhaust auth threads, and measure deprovisioning latency separately from login latency. Finally, audit-log volume scales with attempts, including attacks: at stuffing volumes the append-only log can grow faster than the session store, so retention tiers and sampling of failed-attempt detail must be decided before an incident decides them.

### Sources

- [RFC 7636: Proof Key for Code Exchange](http://www.rfc-editor.org/info/rfc7636)
- [W3C Web Authentication Level 3](https://www.w3.org/TR/webauthn-3/)

## Rubric and closing

Rubric: requirements/threat model (20), login/hashing capacity maths (15), sessions/tokens/revocation (25), OAuth/OIDC + SSO correctness (20), MFA/recovery/abuse defence (15), failure behaviour (5).

Closing: "Short-lived JWTs validated locally, rotating refresh tokens with reuse detection, and server-side sessions where instant revocation matters. Passwords use Argon2id with capacity planned for hashing cost, breached-password screening and risk-based step-up blunt credential stuffing, and passkeys are the preferred second factor. OAuth is authorization-code with PKCE and exact redirect matching; enterprise SAML/OIDC plus SCIM deprovisioning revokes live sessions. Recovery gets the same suspicion as login, because attackers use whichever door is weaker."
