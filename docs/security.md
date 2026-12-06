# Security and privacy design

Healthcare messaging needs guarantees that a prompt alone cannot give. These controls are enforced in code and covered by automated tests.

## Inbound messages

| Control | Purpose |
|---|---|
| HMAC-SHA256 verification of every Meta webhook with the app secret | Only Meta can deliver messages |
| Allowlist of registered test numbers (E.164 normalisation) | Prototype talks only to approved testers |
| Message de-duplication and a debounce window | Retries and rapid bursts do not double-reply |
| 64 KB body limit | Resource protection |

## Dashboard access

| Control | Detail |
|---|---|
| Sessions | Random 256-bit token; only its SHA-256 hash is stored; `HttpOnly; Secure; SameSite=Strict`; idle and absolute expiry |
| CSRF | Custom header required on every write, plus Origin checks |
| Passwords | PBKDF2 with per-user salt; work factor upgraded on next sign-in; constant-time comparison; same timing for unknown accounts |
| Two-step sign-in | TOTP (RFC 6238) with replay protection; one-time recovery codes stored hashed; policy can require it for all staff |
| Lockout | Sign-in locked for 15 minutes after repeated failures |
| Roles | Owner / manager / receptionist checked on every API route; a snapshot test pins the permission matrix |
| Audit log | Sign-ins, new devices, identity reveals, publishing, campaign launches and settings changes |

## Patient data

- Identity numbers are **AES-GCM encrypted** with a per-deployment key (HKDF-derived), always masked in the UI; each reveal is audited.
- **Redaction before AI:** names, identity numbers, phone numbers and emails are removed from any text sent to the model.
- **Retention:** transcripts are purged automatically after a configurable period; data-subject requests (access, correction, deletion) are tracked with due dates.
- **Marketing consent** is recorded per patient. STOP and START are honoured immediately; consent, opt-out, quiet hours, a 2-per-30-days frequency cap and a 7-day duplicate guard are re-checked **at send time**, not only at launch. A global emergency stop halts every campaign.

## AI safety rules

- Prices, treatments and offers come only from the clinic's **published** knowledge snapshot; the model cannot invent or discount them.
- Model output is structured and **validated**: a model reply can never confirm, cancel or reschedule a booking by itself.
- Emergencies (swelling, bleeding, trauma) and medical questions are **escalated to staff** with a safety message; no diagnosis or prescriptions.
- AI campaign copy passes a compliance checker (no claims, pressure wording, prices or health details) before staff can submit it.

## Web hardening

Strict CSP (`default-src 'self'`, no inline scripts, `frame-ancestors 'none'`), HSTS, `X-Content-Type-Options`, `Referrer-Policy: no-referrer`, a restrictive Permissions-Policy, self-hosted fonts and no third-party scripts.

## Public demo isolation

| Risk | Control |
|---|---|
| Reaching private data | A separate Worker with its own Durable Objects; it cannot reach staging objects |
| Real messaging | No WhatsApp or Meta secrets; webhook, Flow, media, feed and external-API paths return 404 |
| Visitors seeing each other | One sandbox per visitor (80-bit random id plus a session token); the object rejects any other tenant |
| Storage abuse | Unknown or expired sandbox ids are refused before anything is written; sandboxes delete themselves after 60 minutes; uploads are disabled; 64 KB bodies |
| Cost and quota abuse | Daily cap on new sandboxes; per-network hourly cap (network hashed daily, never stored raw); shared daily AI budget plus a per-sandbox AI cap; runs on the free tier, which cannot be charged |
| Account takeover paths | Sign-in, sign-up, staff management, security settings, backups, API tokens, push and website fetching are disabled in the demo |
