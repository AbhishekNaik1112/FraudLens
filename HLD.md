# High-Level Design (HLD) — FraudLens

## 1. System Architecture Overview

```text
+-------------------------------------------------------------------+
|               Browser Client (Next.js Pages Router)               |
|  pages/dashboard.tsx  |  pages/login.tsx  |  about, contact, idx  |
|  - Zustand authStore (localStorage)                               |
|  - SWR hooks (useRiskCount, TrendChart, FraudList)                |
|  - Chart.js (Bar + Pie) & shadcn/ui Radix components              |
+--------+-------------------------------+----------------------+---+
         | REST /api/*                   | @google/genai        |
         v                               v                      |
+-----------------------------+   +-------------------------+   |
| Next.js API Routes          |   | Gemini API              |   |
| pages/api/                  |   | model: gemini-2.0-flash |   |
|  - auth.ts                  |   +-------------------------+   |
|  - fraud-data.ts            |                                 |
|  - fraud-trends.ts          |                                 |
|  - fraud-action.ts          |                                 |
|  - seed.ts                  |                                 |
+--------------+--------------+                                 |
               | Mongoose ODM (lib/mongoose.ts)                 |
               v                                                |
+---------------------------------------------------------------+
|                         MongoDB Atlas                         |
|  Collections: users, fraudapps, fraudurls                     |
+---------------------------------------------------------------+
```

## 2. Core Components & Responsibilities

- **Presentation & Dashboard Layer (`pages/`, `components/`):**
  - `pages/dashboard.tsx`: Protected workspace hosting 4 KPI summary cards, `FraudChatbot`, `TrendChart`, and `FraudList`.
  - `components/TrendChart.tsx`: Fetches `/api/fraud-trends` via SWR and renders daily `Bar` and weekly-bucketed `Pie` charts with risk-threshold color coding.
  - `components/FraudList.tsx`: Displays `fraudulent_apps` and `fraudulent_urls` with risk/status badges and triggers `POST /api/fraud-action` mutations.
  - `components/FraudChatbot.tsx`: Hydrates `/api/fraud-data` on mount and prompts `gemini-2.0-flash` with JSON context + user question.
- **State & Utilities (`store/authStore.ts`, `utils/riskCount.ts`):** Manages persisted authentication flags in Zustand and derives aggregate KPI counters (`totalAlerts`, `highRisk`, `mediumRisk`, `resolved`) from SWR-cached `/api/fraud-data`.
- **Next.js API & Persistence Layer (`pages/api/`, `lib/mongoose.ts`, `models/`):** Exposes serverless JSON endpoints backed by cached Mongoose connections to MongoDB.

## 3. Primary Data Flows

### Dashboard Load & Trend Aggregation
1. `dashboard.tsx` verifies `isAuthenticated` from `useAuthStore` (redirecting to `/login` if false).
2. `useRiskCount` and `FraudList` subscribe to `GET /api/fraud-data`, returning all `FraudApp` and `FraudUrl` documents.
3. `TrendChart` fetches `GET /api/fraud-trends`, which runs two MongoDB `$group` aggregations over `$reported_on` and `$detected_on`, merges counts by `YYYY-MM-DD`, and returns chronologically sorted daily buckets.

### Analyst Triage Mutation & AI Query
1. Analyst selects an action (`report`, `block`, `investigate`) -> `POST /api/fraud-action` updates `actionStatus` on `FraudApp` or `FraudUrl` and SWR `mutate()` refreshes the list and KPI cards.
2. Analyst submits a question in `FraudChatbot` -> client attaches fetched `fraudData` JSON as prompt context and calls `ai.models.generateContent({ model: 'gemini-2.0-flash', contents: prompt })`.

## 4. Technology Stack & Trade-offs

| Choice | Rationale | Trade-off |
|---|---|---|
| **Next.js Pages Router + API Routes** | Co-locates React UI and serverless MongoDB endpoints in a single Vercel deployment unit. | Client-side Gemini SDK (`NEXT_PUBLIC_GEMINI_API`) exposes key if not proxied through a server route; should be moved server-side for production hardening. |
| **MongoDB + Mongoose Aggregation** | Flexible schema for heterogeneous app and URL telemetry plus native `$dateToString` daily grouping. | Unindexed full-collection `.find({})` in `fraud-data.ts` assumes moderate dataset sizes; pagination/projection needed at larger scale. |
| **SWR + Zustand** | Automatic client cache deduplication and instant `mutate()` UI refresh after triage actions. | Authentication state currently relies on `localStorage` flag rather than signed `HttpOnly` JWT cookies. |

## 5. Security, Auth & Trust Boundaries

- **Role Model (`models/User.ts`):** Enforces `role` enum (`['Admin', 'Analyst']`) with unique `email`.
- **Route Guards:** `/dashboard` redirects unauthenticated client sessions to `/login`; API routes validate HTTP verbs (`405`) and required body parameters (`400`).

## 6. Deployment, Observability & Failure Modes

- **Deployment:** Hosted on Vercel (`fraudlens.vercel.app`) backed by MongoDB Atlas.
- **Failure Modes:** SWR error states render destructive `Alert` banners in `TrendChart` and `FraudList`; Gemini API failures catch gracefully and append a user-facing fallback message in `FraudChatbot`.
