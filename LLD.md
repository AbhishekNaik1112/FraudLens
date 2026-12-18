# Low-Level Design (LLD) — FraudLens

## 1. Codebase / Module Structure

```text
client/
  lib/
    mongoose.ts              Cached MongoDB connection helper (global cache for serverless)
    utils.ts                 Tailwind class merge helper (cn)
  models/
    User.ts                  Mongoose User schema (email, password, role: Admin|Analyst)
    FraudApp.ts              Mongoose FraudApp schema
    FraudUrl.ts              Mongoose FraudUrl schema
  pages/
    _app.tsx, _document.tsx  Next.js app shell
    index.tsx, about.tsx, contact.tsx, login.tsx
    dashboard.tsx            Authenticated analytics & triage dashboard
    api/
      auth.ts                POST login handler
      fraud-data.ts          GET all FraudApp + FraudUrl records
      fraud-trends.ts        GET MongoDB daily $group aggregation across apps + urls
      fraud-action.ts        POST actionStatus update (app | url)
      seed.ts                Database seed endpoint
  components/
    Layout.tsx, Navbar.tsx   Page chrome & navigation
    TrendChart.tsx           Chart.js Bar (daily) + Pie (weekly buckets)
    FraudList.tsx            Tabulated apps/URLs + triage action buttons + badges
    FraudChatbot.tsx         Gemini 2.0 Flash assistant seeded with /api/fraud-data
  store/authStore.ts         Zustand store persisted to localStorage ('isAuthenticated')
  utils/riskCount.ts         useRiskCount() SWR hook deriving KPI totals
```

## 2. Data Models & Schema Design (`models/`)

### `User` (`models/User.ts`)
- `email`: `String`, `required: true`, `unique: true`
- `password`: `String`, `required: true`
- `role`: `String`, `required: true`, `enum: ['Admin', 'Analyst']`

### `FraudApp` (`models/FraudApp.ts`)
- `app_name`: `String` (required)
- `developer`: `String` (required)
- `category`: `String` (required)
- `risk_level`: `String` (required)
- `reported_on`: `Date` (required)
- `actionStatus`: `String`, `default: 'none'`

### `FraudUrl` (`models/FraudUrl.ts`)
- `url`: `String` (required)
- `risk_level`: `String` (required)
- `detected_on`: `Date` (required)
- `category`: `String` (required)
- `actionStatus`: `String`, `default: 'none'`

## 3. Interface Contracts (`pages/api/`)

| Endpoint | Method | Request | Response |
|---|---|---|---|
| `/api/auth` | `POST` | `{ email, password }` | `200 { success: true, message }` or `401` / `405` |
| `/api/fraud-data` | `GET` | — | `200 { fraudulent_apps: FraudApp[], fraudulent_urls: FraudUrl[] }` |
| `/api/fraud-trends` | `GET` | — | `200 Array<{ date: "YYYY-MM-DD", fraud_cases_detected: number }>` sorted ascending |
| `/api/fraud-action` | `POST` | `{ entityType: "app" \| "url", id: string, action: string }` | `200 { success: true, message, data }` or `400` / `404` / `405` / `500` |

## 4. Core Algorithms & Processing Pipelines

1. **Daily Trend Merge (`pages/api/fraud-trends.ts`):**
   - Pipeline 1 (`FraudApp`): `$group` by `{ $dateToString: { format: "%Y-%m-%d", date: "$reported_on" } }`, `$sum: 1`.
   - Pipeline 2 (`FraudUrl`): `$group` by `{ $dateToString: { format: "%Y-%m-%d", date: "$detected_on" } }`, `$sum: 1`.
   - Merges both maps by ISO date string into `trendsMap[date]` and sorts lexicographically (`a.date.localeCompare(b.date)`).
2. **Weekly Chart Bucketing (`components/TrendChart.tsx`):**
   - Groups daily trend entries into `Week ${Math.ceil(date.getDate() / 7)}` buckets and assigns threshold-based RGBA palette colors (`<=2`, `<=4`, `<=10`, `>10` for bars; `<10`, `<15`, `<20`, `>=20` for pie slices).
3. **KPI Derivation (`utils/riskCount.ts`):**
   - Subscribes to `/api/fraud-data` via SWR and aggregates `totalAlerts`, `highRisk` (`risk_level === 'high'`), `mediumRisk` (`risk_level === 'medium'`), and `resolved` (`actionStatus === 'block'`) across both `fraudulent_apps` and `fraudulent_urls`.
4. **AI Context Prompting (`components/FraudChatbot.tsx`):**
   - Prepends `Fraud Data Context:\n${JSON.stringify(fraudData, null, 2)}` to the analyst query and requests plain-text output (no markdown `*`/`#`) from `gemini-2.0-flash`.

## 5. Edge Cases & Error Handling

- **Missing Document / Invalid Entity (`fraud-action.ts`):** Rejects unknown `entityType` (`400`) and non-existent ObjectIds (`404`) before returning `500` on unexpected DB failures.
- **Unauthenticated Navigation (`dashboard.tsx`):** Renders a loading spinner while redirecting to `/login` when `useAuthStore().isAuthenticated` is `false`.
- **LLM / Network Errors (`FraudChatbot.tsx`, `TrendChart.tsx`, `FraudList.tsx`):** Catches fetch/API errors and displays non-crashing UI error alerts or assistant fallback messages.

## 6. Verification & Testing Strategy

- **Build & Type Verification:** `npm run lint` (ESLint + Next rules) and `npm run build` (TypeScript compilation + Next.js static/serverless bundle verification) inside `client/`.
- **API & UI Checks:** Verify `/api/fraud-data`, `/api/fraud-trends`, and `/api/fraud-action` status codes + response payloads against seeded MongoDB records (`/api/seed`), and validate SWR UI updates on `/dashboard`.
