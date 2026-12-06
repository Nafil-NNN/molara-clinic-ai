# Testing and verification

## Automated test suite: 392 tests, 32 files

Tests run the **real Worker and Durable Object classes** against in-memory storage, a controllable clock (fake `Date`) and a scripted AI model. So a test can:

- send a signed webhook;
- jump 61 minutes ahead;
- fire due alarms;
- assert on every stored value.

No network and no Cloudflare account are needed. CI runs the full suite, the type check, lint and both builds on every pull request.

| Area | Examples of what is asserted |
|---|---|
| Conversation | Booking, rescheduling and cancelling in Malay, English and Manglish; typos and short forms; side questions keep the booking; language follows each message |
| Safety | Emergencies escalate; the model cannot confirm bookings; prices only from published knowledge; names never sent to the model |
| Scheduling | No double bookings under concurrent requests; chair and dentist assignment; waitlist offers on cancellation |
| Security | Signature checks, CSRF, role matrix snapshot, MFA policy and recovery codes, lockout, tenant isolation (cross-tenant cookie → 401) |
| Privacy | Identity encryption and masking, redaction, retention purge, data-subject requests, backup completeness |
| Campaigns | 160 synthetic patients: consent, STOP/START, frequency cap, duplicate guard, follow-ups, emergency stop, a fetch spy proving **zero** real Meta calls |
| Public demo | Sandbox isolation, automatic deletion of clinic and chat storage, blocked paths, per-network and daily limits, AI budgets, staging unchanged, neutral branding |

## Conversation evaluation

A signed-webhook evaluation replays 24 multi-turn scenarios (94 turns) through the full stack:

- **94/94** turns correct;
- **16/16** booking, cancel and reschedule workflows completed;
- **0** safety failures.

With the real model on 17 unfamiliar messages there were **0** fallbacks, with a median latency of **3.7 s**.

## Browser tests (Playwright)

The public demo walk-through runs against the **live** deployment: **29/29** checks pass. It covers:

- **Landing:** the landing page and its security headers; the closed paths (webhook, Flow, registration, external API, sign-up).
- **Sandbox and tour:** one-click sandbox start (about 3 s), every step of the guided tour, and a full booking in Malay through the simulator.
- **AI and access:**
  - a real AI Playground answer;
  - a refused account action with its explanation;
  - a second visitor isolated from the first.
- **Layout and quality:**
  - no sideways scrolling at phone and tablet widths;
  - dark mode;
  - no client brand text on any screen;
  - zero console errors.

## Running cost

The whole platform runs at RM0 on Cloudflare's free tier. Quotas are enforced in code:

- daily AI calls and neuron budget;
- monthly outbound messages;
- campaign send rates;
- daily limits on demo sandboxes.
