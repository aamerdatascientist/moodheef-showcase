<div align="center">

# Moodheef · مضيف

**A cloud hotel management platform (PMS) for Saudi Arabia, built for large Makkah hotels.**
Front desk, rooms and housekeeping, one ticket engine, government reporting and an owner cockpit,
in Arabic and English.

Private codebase · Showcase only · In active development

</div>

![Owner portfolio cockpit: two hotels side by side with occupancy, arrivals, tickets, compliance and integrations](screenshots/owner-cockpit-en.png)

> **About this repository.** Moodheef ("host" in Arabic) is a commercial product, so its source code
> is private. This page shows what it does and how it is built. Everything in the screenshots is dummy
> data: a fictional 1,250-room reference hotel in Makkah and a second 120-room hotel, loaded through
> the product's own import tool.

## Why it exists

Hotels near the Haram run at a scale most PMSs aren't designed for: buses of 40 pilgrims arriving at
once, rooming lists in Excel, families who must share a floor, guest messages in Gulf Arabic, Urdu,
Indonesian and Turkish, and guest reporting to the authorities (Shomoos, NTMP) for every check-in.
Moodheef is built around that reality.

## What it does

- **Owner portfolio cockpit.** Every hotel an owner has, live and side by side: occupancy, arrivals, departures, room status, open tickets and SLA breaches, guest rating, compliance, staff and integration health. A GM daily report can be downloaded per hotel.
- **Front desk.** A live 3D room board (three.js) covering 1,250 rooms, with arrivals and departures, single and bulk check-in (a whole bus in one call), room moves, and Hijri and Gregorian dates.
- **One ticket engine.** Guest requests, complaints, maintenance, internal issues and support all become one ticket object. It arrives from WhatsApp, email, the in-room QR page, staff or OTA messages, and has SLA clocks, routing by skill, shift and workload, escalation and a closure rating.
- **AI on messages.** The AI classifies type and priority, detects the language, translates between guest and staff languages, answers FAQs from the hotel's knowledge base, and drafts complaint replies for a person to approve. It never acts on money.
- **Government reporting.** Shomoos and NTMP submissions, single and bulk, with retries, deadline alerts and an audit trail.
- **Staff phone app.** Tasks, lost and found, and shifts. It works offline and merges conflicting edits without losing an update.
- **Guest pages.** A QR code in each room opens a request and room-service page, plus self check-in.
- **Onboarding.** An import wizard with AI column matching and an exact reconciliation report, so a hotel can move from its old system without losing a booking.

## Screens

| Front desk · live 3D room board | Front desk · ticket queue |
| --- | --- |
| ![3D room board of the 25-floor reference hotel](screenshots/front-desk-room-board-en.png) | ![Tickets sorted by how close they are to breaching SLA](screenshots/front-desk-tickets-en.png) |

| Owner cockpit · Arabic |
| --- |
| ![Owner cockpit in Arabic, right-to-left](screenshots/owner-cockpit-ar.png) |

## Architecture

![System architecture: web app, API with ticket engine and business modules, outbox and workers, PostgreSQL with row-level security, and adapters to outside systems](screenshots/architecture.png)

**Key design choices**

- **A modular monolith.** There is one deployable, with strict module boundaries enforced by NestJS modules.
- **Multi-tenant from the first line.** Every tenant table carries `owner_id` and `property_id`, and PostgreSQL **row-level security** enforces isolation in the database, not just in the API.
- **API first.** Every capability is a documented REST `/v1` endpoint (OpenAPI), with idempotency keys and bilingual errors. The web app uses the same public API as partners do.
- **Events for everything.** Each change writes an audit row and an outbox row in the same transaction. From there, workers fan out to signed webhooks (HMAC with retries), a live SSE stream and reporting projections.
- **Every outside system sits behind an adapter with an in-repo simulator.** This covers Shomoos, NTMP, WhatsApp, email, channel managers and IoT door locks, so development and tests never wait on outside approvals.
- **The mock day.** A scripted scenario runs the reference hotel through a full day via the public API (hundreds of arrivals, a bus check-in, a peak shift of requests, compliance and channel bookings) on every change in CI.

| Layer | Stack |
| --- | --- |
| Backend | TypeScript (strict), Node.js, NestJS, Kysely, Zod |
| Database | PostgreSQL with row-level security, plain SQL migrations, a PostgreSQL-backed job queue and outbox |
| Web | React 19, Vite, TanStack Query, three.js, full RTL |
| AI | Claude API behind an internal adapter, plus a deterministic local stand-in for tests |
| Tests | Vitest, with unit, integration (real PostgreSQL), scenario and load tests |
| Delivery | Docker, CI/CD with GitHub Actions |

---

Built by [Aamer](https://github.com/aamerdatascientist). Interested in a demo? Open an issue on this repository.
