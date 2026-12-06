# Molara — AI front desk for dental clinics

**An AI assistant that answers WhatsApp in Malay and English, books appointments without double bookings and hands over to staff, plus the live dashboard the clinic team works in.**

[**▶ Try the live demo**](https://molara-demo.nnn-labs.workers.dev) · no sign-up · your own private sandbox with synthetic data, deleted after 60 minutes

![A simulated patient books a scaling appointment in Malay](docs/media/whatsapp-booking.gif)

> **About this repository.** This is the public case study for a full-stack product I designed and built as a commercial prototype for a Malaysian dental clinic. The client's name is withheld and the brand is neutral ("Molara"). The production source code stays private; this repository documents the architecture, security design, testing and results, and links to a live demo running the same code.

---

## What it does

| For patients (WhatsApp) | For clinic staff (dashboard) |
|---|---|
| Ask prices, treatments and opening hours in Malay, English or Manglish | **Live Inbox** with one-tap staff takeover; the assistant stays silent until staff hand the chat back |
| Book, reschedule or cancel in a few taps; availability is re-checked by the server | **Calendar** with chairs and dentists assigned automatically; no double bookings |
| Get reminders, recall messages and review requests | **Patients**: profiles, consent, tags, masked identity numbers, privacy requests |
| Emergencies and medical questions go straight to staff | **Campaigns**: consent-aware WhatsApp marketing with an AI copywriter and an emergency stop |
| Type STOP to opt out of promotions at any time | **AI Playground** to test answers against draft knowledge before publishing |
| | **Clinic knowledge** with versioned publishing and rollback; **Reports** and analytics |

![Guided tour of the dashboard](docs/media/guided-tour.gif)

## Live demo

**https://molara-demo.nnn-labs.workers.dev**

- One click creates a **private sandbox**: a synthetic clinic with 160 patients, conversations, appointments and campaigns.
- A 10-step **guided tour** walks through the product; then explore freely.
- Use **Simulate customer** to chat as a patient and watch bookings appear in the calendar live.
- The sandbox **deletes itself after 60 minutes**. Nothing you do is visible to anyone else.

## Real vs simulated

| Real | Simulated in the public demo |
|---|---|
| Cloudflare Workers + Durable Objects backend (the same code as the private build) | WhatsApp delivery: a built-in simulator replaces the phone network |
| Workers AI model calls (Gemma), with a daily budget | Patients, bookings and history: synthetic only |
| Sessions, roles, CSRF protection, tenant isolation | Campaign delivery, read and reply outcomes |
| Live updates over WebSockets | Practice-management system and payments |
| Conversation engine, booking rules and safety checks | The clinic brand |

The **private build** has also been tested end to end with the **real WhatsApp Cloud API** (Meta test number, registered testers only): signed webhooks, replies, interactive buttons and read receipts.

## Architecture

```mermaid
flowchart LR
  P([Patient on WhatsApp]) -- signed webhook --> W
  S([Customer simulator]) -- same path --> W
  subgraph CF[Cloudflare edge]
    W[Worker<br/>signature check · sessions · CSRF · roles · rate limits]
    subgraph DO[Durable Objects · one set per clinic]
      C[(Clinic<br/>staff · calendar · knowledge · patients · campaigns · audit)]
      CH[(Chat<br/>one per conversation)]
      H[(Hub<br/>WebSocket fan-out)]
    end
    AI[Workers AI · Gemma]
  end
  W --> CH
  CH -- intent router first --> CH
  CH -- only when needed --> AI
  CH -- validated actions --> C
  C --> H
  H -- live events --> D([React dashboard])
  D -- JSON API --> W
```

**Key design decisions** (more in [docs/architecture.md](docs/architecture.md)):

1. **A deterministic intent router runs before any AI.** Booking, cancelling, rescheduling, name changes and "what's my name" are handled by rules that understand Malay, English, Manglish, short forms and typos. The AI model handles the long tail.
2. **Hybrid AI with validated actions.** The model may *suggest* an action. The server checks it against the conversation stage and the clinic's data, so a model reply can never confirm a booking or invent a price by itself.
3. **Durable Objects as the source of truth.** Each clinic and each conversation is a strongly consistent object. Bookings, quota checks and publishing can't race each other, and there is no external database to run.
4. **Tenant isolation by construction.** Object names are namespaced per business, and every call carries a tenant header that the object checks against the tenant it was created for.
5. **Free-tier first.** The whole platform runs on Cloudflare's free tier (RM0) with server-side caps on AI usage, outbound messages and campaign sends.

## Security and privacy

- Meta webhook **signature verification** (HMAC-SHA256) and an allowlist of registered test numbers.
- **HttpOnly, SameSite=Strict** sessions; a **CSRF** header plus Origin checks on every write; role-based access (owner / manager / receptionist).
- **Two-step sign-in** (TOTP with recovery codes), lockout after repeated failures, PBKDF2 password hashing that is upgraded on the next sign-in.
- Identity numbers are **AES-GCM encrypted** and masked; every reveal is audited. Names and identity numbers are **redacted before any text reaches the AI model**.
- Marketing **consent, STOP opt-outs, quiet hours and frequency caps** are enforced on the server and re-checked at send time.
- Strict **Content-Security-Policy**, `frame-ancestors 'none'`, HSTS, no third-party scripts, self-hosted fonts.
- The public demo runs as a **separate Worker**: no secrets and no WhatsApp access, isolated self-deleting sandboxes, per-network and daily limits, and a shared daily AI budget.

Full details: [docs/security.md](docs/security.md).

## Testing and results

| Evidence | Result |
|---|---|
| Automated tests (Vitest; real Worker and Durable Object classes on in-memory storage with a controllable clock) | **392 / 392** passing, run in CI on every pull request |
| Signed-webhook conversation evaluation (24 scenarios) | **94 / 94** turns and **16 / 16** workflows correct, **0** safety failures |
| Real AI model on unfamiliar messages (Malay / English / Manglish) | **17 / 17** answered without a fallback; median **3.7 s** |
| AI campaign copywriter (real model) | **10 / 10** drafts passed the compliance checks |
| Campaign simulation (160 synthetic patients) | Consent, STOP, duplicate and frequency rules held; **0** real messages sent |
| Live public demo, browser walk-through (Playwright) | **29 / 29** checks on desktop, tablet, phone and dark mode; no console errors |

Details and methodology: [docs/testing.md](docs/testing.md).

## Tech stack

**Frontend:** TypeScript, React 19, Vite, Tailwind CSS, Motion, Zustand · **Backend:** Cloudflare Workers, Durable Objects (SQLite), WebSockets, Workers AI (Gemma) · **Integrations:** WhatsApp Cloud API (webhooks, interactive messages) · **Quality:** Vitest, Playwright, ESLint, GitHub Actions

## Screenshots

| | |
|---|---|
| ![Landing page](docs/media/landing.png) | ![Today overview with guided tour](docs/media/today-tour.png) |
| ![Live Inbox](docs/media/inbox.png) | ![Calendar](docs/media/calendar.png) |
| ![Campaigns](docs/media/campaigns.png) | ![AI Playground](docs/media/ai-playground.png) |
| ![Patients](docs/media/patients.png) | ![Reports](docs/media/reports.png) |

<p>
  <img src="docs/media/mobile-landing.png" width="200" alt="Landing page on a phone">
  <img src="docs/media/mobile-dashboard.png" width="200" alt="Dashboard on a phone">
  <img src="docs/media/dark-tablet.png" width="420" alt="Dark mode on a tablet">
</p>

## My role

I designed and built the product end to end as the sole engineer, using AI coding assistants under my direction and review:

- product scope and UX for a non-technical clinic team;
- the conversation engine, booking rules and AI safety layer;
- the Cloudflare backend, security model and multi-tenant isolation;
- the React dashboard;
- the test strategy and CI;
- deployment and the public demo.

## Status

A working prototype on a private staging environment, connected to a Meta test number. Before production it still needs Meta business verification and an approved clinic number, a privacy (PDPA) review and clinic sign-off. The integration with the clinic's practice-management system is deliberately left out of scope.

---

© 2026 Nafil-NNN. Documentation and media are shared for portfolio review. The source code is private and not licensed for reuse.
