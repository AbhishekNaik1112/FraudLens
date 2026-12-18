# Product Requirements Document (PRD) — FraudLens

## 1. Problem Statement & Background

Security and trust-and-safety teams reviewing suspected malicious mobile applications and phishing URLs need a single operational workspace to monitor incoming alerts, inspect daily detection trends, take triage actions (`report`, `block`, `investigate`), and query active incidents in plain English without manually writing database queries.

**FraudLens** is a Next.js + MongoDB + Gemini AI fraud-monitoring and investigation dashboard that surfaces real-time app/URL risk alerts via SWR, aggregates daily fraud trends, tracks triage statuses, and embeds an AI analyst assistant grounded in live database records.

## 2. Target Users & Core Use Cases

| Persona | Primary Use Cases |
|---|---|
| **Fraud Analyst** | Monitor real-time risk summary cards (`Total Alerts`, `High Risk`, `Medium Risk`, `Resolved`), review flagged apps and URLs, apply triage actions, and ask the Gemini assistant questions about active fraud records. |
| **Security Admin** | Oversee overall fraud trend trajectories (daily/weekly distribution charts), audit analyst triage actions, and manage access across the portal. |

## 3. Functional Requirements

- **FR-1 — Authentication & Session Guard:** Authenticate users via `POST /api/auth` against the MongoDB `User` collection (`Admin` and `Analyst` roles), persist client auth state in Zustand (`useAuthStore` synced with `localStorage`), and redirect unauthenticated `/dashboard` visitors to `/login`.
- **FR-2 — Live Fraud Inventory & Risk Counters:** Serve flagged applications (`FraudApp`) and malicious URLs (`FraudUrl`) from `GET /api/fraud-data`, and compute `totalAlerts`, `highRisk`, `mediumRisk`, and `resolved` metrics client-side via `useRiskCount` (backed by SWR).
- **FR-3 — Daily Fraud Trend Analytics:** Aggregate `FraudApp` (`reported_on`) and `FraudUrl` (`detected_on`) counts by calendar date (`%Y-%m-%d`) via MongoDB aggregation pipelines in `GET /api/fraud-trends` and render daily bar charts and weekly distribution charts (`Chart.js`).
- **FR-4 — Incident Triage Actions:** Allow analysts to mutate `actionStatus` (`report`, `block`, `investigate`) on any `app` or `url` record via `POST /api/fraud-action`, immediately revalidating SWR cache (`mutate()`) so counts and badges reflect the update.
- **FR-5 — Gemini-Powered Fraud Assistant (`FraudChatbot`):** Fetch live `/api/fraud-data` context and send analyst natural-language questions alongside serialized fraud records to `gemini-2.0-flash` via `@google/genai`, returning plain-text answers inside a scrollable chat card.

## 4. Non-Functional Requirements

- **NFR-1 — Responsive Real-Time Updates:** SWR data fetching and cache mutation keep KPI cards, lists, and action badges synchronized without full page reloads.
- **NFR-2 — Connection Reuse:** `lib/mongoose.ts` caches Mongoose connections across Next.js API route invocations to avoid connection exhaustion in serverless deployments (Vercel).
- **NFR-3 — Input & Method Validation:** API routes enforce allowed HTTP methods (`405`), required payload fields (`400`), and missing-document responses (`404`).

## 5. Out of Scope / Non-Goals

- Automated network blocking/takedowns on external app stores or DNS registrars.
- Streaming packet capture or ML model training pipelines inside the Next.js app.
- Multi-tenant organization billing.

## 6. Acceptance & Success Criteria

- Authenticated users load `/dashboard` and view KPI counters, daily/weekly Chart.js visualizations, and the tabbed `FraudList` populated from MongoDB.
- Clicking `report`, `block`, or `investigate` dispatches `POST /api/fraud-action`, persists `actionStatus` in MongoDB, and refreshes UI state via SWR `mutate()`.
- Submitting a query in `FraudChatbot` sends live `/api/fraud-data` context to Gemini and appends the assistant response to the conversation view.
