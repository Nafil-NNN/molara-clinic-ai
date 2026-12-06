# Architecture

## System overview

```mermaid
flowchart TB
  subgraph Clients
    WA([WhatsApp Cloud API])
    SIM([Customer simulator])
    DASH([React dashboard])
  end
  subgraph Worker[Cloudflare Worker · stateless]
    WH[Webhook: HMAC signature + allowlist]
    API[JSON API: session · CSRF · role checks · body limits]
    LIVE[WebSocket upgrade: session check]
  end
  subgraph Objects[Durable Objects · per tenant]
    CLINIC[(Clinic: staff, sessions, calendar, knowledge snapshots,<br/>patients, campaigns, quotas, audit log)]
    CHAT[(Chat: one per conversation:<br/>transcript, stage, takeover state)]
    HUB[(Hub: hibernatable WebSockets)]
  end
  AI[Workers AI · Gemma]
  WA --> WH --> CHAT
  SIM --> API --> CHAT
  DASH --> API --> CLINIC
  DASH <--> LIVE <--> HUB
  CHAT <--> CLINIC
  CHAT -. long-tail questions .-> AI
  CLINIC --> HUB
```

Why Durable Objects: each clinic needs **one consistent place** for the calendar, so two patients can never book the same chair at the same time. A Durable Object processes one request at a time between storage operations, which gives that guarantee without running a database server. Each conversation is its own object, so chats scale independently.

## From message to booking

```mermaid
sequenceDiagram
  participant P as Patient
  participant W as Worker
  participant C as Chat object
  participant R as Intent router
  participant M as AI model
  participant K as Clinic object
  P->>W: "nak buat appointment scaling esok pagi"
  W->>W: verify signature, allowlist, dedupe
  W->>C: message
  C->>R: classify (Malay/English/Manglish, typos, short forms)
  R-->>C: intent = book, treatment = scaling, time = tomorrow morning
  C->>K: free slots (scaling, tomorrow, morning)
  K-->>C: 3 slots
  C-->>P: slot buttons
  P->>C: taps 11:00
  C->>K: book (re-checks availability, assigns chair + dentist)
  K-->>C: confirmed + reference
  C-->>P: confirmation
  K-->>W: live event to the dashboard calendar
  Note over C,M: Questions the router cannot answer go to the model<br/>with stage context. Its suggested action is validated<br/>by the server before anything happens.
```

## Conversation engine

- **Workflow stages:** browsing → choosing a treatment → choosing a time → name → summary → confirmed. Every message is interpreted in the context of the current stage. A side question ("how much is it?") is answered without losing the booking.
- **Deterministic first:** book, reschedule, cancel, name declarations and "what's my name" never depend on the model.
- **Model second:** the model receives only the context it needs, with names and identity numbers redacted. It returns structured output (reply, language, intent, suggested action). Slightly malformed output is parsed leniently; unsafe or unsupported actions are discarded.
- **Language:** detected per message, so a patient can switch between Malay and English mid-conversation.
- **Human takeover:** staff take over with one tap; the assistant is silent until they hand the chat back, and it resumes automatically after a period of staff inactivity.

## Knowledge and safety

Clinic facts (treatments, prices, hours, FAQs) live in a **draft**. Staff test the draft in the AI Playground, then publish an **immutable versioned snapshot**; rollback is one click. The assistant quotes prices only from the published snapshot and labels them as ranges confirmed at the clinic.

## Multi-tenancy

```mermaid
flowchart LR
  R[Request with session cookie<br/>business~token] --> W[Worker]
  W -->|tenant id from cookie| N["Object names: tenant|clinic|clinic,<br/>tenant|chat|conversation"]
  N --> O[(Objects)]
  O -->|X-Tenant header must equal<br/>the tenant bound at creation| O
```

Every object binds to one tenant the first time it is used and rejects calls for any other tenant (403). That is a second line of defence behind the Worker's own checks.

## Public demo sandboxes

```mermaid
stateDiagram-v2
  [*] --> Guarded: visitor clicks Launch
  Guarded --> Refused: daily cap or per-network hourly cap reached
  Guarded --> Seeding: new sandbox id t-d + 80 random bits
  Seeding --> Active: synthetic patients, chats, campaigns; owner session cookie
  Active --> Expired: alarm after 60 minutes
  Expired --> [*]: chats wiped, all storage deleted
```

The demo is a **separate Worker** with its own objects and no secrets. A sandbox object refuses unknown or expired ids *before* writing anything, so made-up ids can never create storage. AI calls draw on a per-sandbox and a shared daily budget; when it is used up, replies fall back to the deterministic engine.

## Frontend

- React 19 with route-level code splitting; Zustand for global state.
- A small `useApi` hook keeps the last good data visible while it reloads, and refetches when a matching live event arrives over the WebSocket.
- Accessible components: keyboard navigation, visible focus, `aria-live` updates, reduced-motion support, and status shown with icon plus text (never colour alone). Light and dark themes come from semantic tokens.
