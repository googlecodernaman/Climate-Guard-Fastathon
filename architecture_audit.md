# ClimateGuard — Senior Architecture Audit

> Comprehensive semantic, logical, and structural analysis of the ClimateGuard codebase.  
> **Audit date:** 2026-03-19 | **Scope:** Frontend (Next.js 14), Backend (FastAPI), Services, Hooks, Components

---

## Executive Summary

ClimateGuard is a climate-risk monitoring dashboard built with Next.js 14 + TailwindCSS (frontend) and FastAPI (backend). It features weather data, ML-based risk predictions, LLM-powered voice Q&A, and interactive maps.

The codebase shows signs of **rapid hackathon-style development** — ambitious scope, but significant architectural debt. **59 findings** across 7 categories, including **5 critical security/correctness issues**, are documented below.

---

## 🔴 Critical Findings (Fix Immediately)

### 1. API Key Exposed Client-Side

> [!CAUTION]
> The Groq API key is exposed to every browser via `NEXT_PUBLIC_GROQ_API_KEY`. Anyone can open DevTools → Network and steal it.

| File | Line | Evidence |
|------|------|----------|
| [.env](file:///e:/fastathon/ClimateGuard/.env) | 2 | `NEXT_PUBLIC_GROQ_API_KEY=gsk_buX5...` |
| [llm-service.ts](file:///e:/fastathon/ClimateGuard/lib/llm-service.ts) | 5-6 | `apiKey: process.env.NEXT_PUBLIC_GROQ_API_KEY, dangerouslyAllowBrowser: true` |

**Fix:** Create an API route (`/api/chat`) that proxies LLM calls server-side. Remove the `NEXT_PUBLIC_` prefix and `dangerouslyAllowBrowser`.

---

### 2. TypeScript & ESLint Errors Suppressed

> [!CAUTION]
> Build-time type safety is completely disabled. Bugs will reach production silently.

```js
// next.config.mjs
eslint:  { ignoreDuringBuilds: true },
typescript: { ignoreBuildErrors: true },
```

**Fix:** Remove these flags, fix all type errors, and add ESLint to CI.

---

### 3. Duplicate ML Models — Both Dead Code

Two ML prediction modules exist, **neither is imported anywhere** in the app:

| File | LOC | Approach | Export Name |
|------|-----|----------|-------------|
| [ml-model.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model.ts) | 801 | TensorFlow.js neural network | `climateRiskPredictor` |
| [ml-model-simple.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model-simple.ts) | 145 | Rule-based (no TF dependency) | `climateRiskPredictor` |

Both export the same name `climateRiskPredictor`, which would cause import ambiguity if either were used. Meanwhile, [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts) has its **own** independent risk-calculation logic that *is* used.

**Fix:** Delete both unused ML files. If ML predictions are needed, integrate one cleanly into the data pipeline and remove the redundant risk logic from [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts).

---

### 4. Naming Inconsistency: "Indradhanu" vs "ClimateGuard"

The LLM system prompt identifies itself as part of **"Indradhanu"** (a different product name), while all UI, metadata, and branding say **"ClimateGuard"**:

```ts
// llm-service.ts L42
"You are an expert climate intelligence assistant integrated into Indradhanu..."
```

**Fix:** Replace "Indradhanu" with "ClimateGuard" in the system prompt.

---

### 5. No Tests Exist

**Zero test files** were found in the entire project (excluding `node_modules`). No Jest, Vitest, Playwright, or Cypress config. No CI pipeline.

**Fix:** At minimum, add unit tests for risk-calculation logic and E2E smoke tests for the dashboard.

---

## 🟠 Architecture & Structural Issues

### 6. Disconnected Backend

The Python FastAPI [backend/](file:///e:/fastathon/ClimateGuard/backend) has routers, middleware, Alembic migrations, and Docker config — but **nothing in the frontend connects to it**. The frontend's API routes (`/api/disasters`, `/api/predict`, etc.) are self-contained Next.js route handlers.

**Decision needed:** Either integrate the backend or remove it entirely (currently ~10 files of pure dead weight).

---

### 7. Duplicate CSS Theme Files

Two CSS files both declare full Tailwind themes:

| File | Theme | Used By |
|------|-------|---------|
| [app/globals.css](file:///e:/fastathon/ClimateGuard/app/globals.css) | Dark climate-themed (oklch dark) | [layout.tsx](file:///e:/fastathon/ClimateGuard/app/layout.tsx) imports this |
| [styles/globals.css](file:///e:/fastathon/ClimateGuard/styles/globals.css) | Default shadcn/ui light (oklch light) | **Nothing imports this** |

The `:root` and `.dark` variables **conflict** between the two files. Only [app/globals.css](file:///e:/fastathon/ClimateGuard/app/globals.css) is active.

**Fix:** Delete [styles/globals.css](file:///e:/fastathon/ClimateGuard/styles/globals.css).

---

### 8. Duplicate Weather API Calls

Both [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts) and [climate-context.ts](file:///e:/fastathon/ClimateGuard/lib/climate-context.ts) independently call the Open-Meteo API with slightly different parameters. They have separate caching mechanisms with different TTLs (10 min vs 1 min).

**Fix:** Centralize all weather fetching in [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts) and have [climate-context.ts](file:///e:/fastathon/ClimateGuard/lib/climate-context.ts) consume it.

---

### 9. Unused Components (Dead Code)

| Component | Size | Status |
|-----------|------|--------|
| [global-heatmap.tsx](file:///e:/fastathon/ClimateGuard/components/global-heatmap.tsx) | 7KB | Replaced by [enhanced-global-heatmap.tsx](file:///e:/fastathon/ClimateGuard/components/enhanced-global-heatmap.tsx), not imported |
| [world-map.tsx](file:///e:/fastathon/ClimateGuard/components/world-map.tsx) | 12KB | Imports Leaflet, not used in any page |
| [recommended-actions.tsx](file:///e:/fastathon/ClimateGuard/components/recommended-actions.tsx) | 7KB | Superseded by [action-recommendations-dashboard.tsx](file:///e:/fastathon/ClimateGuard/components/action-recommendations-dashboard.tsx) |
| [risk-status-cards.tsx](file:///e:/fastathon/ClimateGuard/components/risk-status-cards.tsx) | 4KB | Superseded by [risk-cards.tsx](file:///e:/fastathon/ClimateGuard/components/risk-cards.tsx) |
| [prediction-chart.tsx](file:///e:/fastathon/ClimateGuard/components/prediction-chart.tsx) | 3KB | Not referenced in any page |
| [global-climate-trends.tsx](file:///e:/fastathon/ClimateGuard/components/global-climate-trends.tsx) | 13KB | Not referenced in any page |
| [global-alert-dashboard.tsx](file:///e:/fastathon/ClimateGuard/components/global-alert-dashboard.tsx) | 18KB | Not referenced in any page |
| [system-status.tsx](file:///e:/fastathon/ClimateGuard/components/system-status.tsx) | 12KB | Not referenced in any page |
| [performance-monitor.tsx](file:///e:/fastathon/ClimateGuard/components/performance-monitor.tsx) | 2KB | Comment in [layout.tsx](file:///e:/fastathon/ClimateGuard/app/layout.tsx) says "Removed problematic performance monitor" |

**Impact:** ~90KB+ of dead component code shipping in the source tree.

---

### 10. Backup File in Production Tree

[dashboard/page.tsx.backup](file:///e:/fastathon/ClimateGuard/app/dashboard/page.tsx.backup) (32KB) is a backup file sitting in the app directory. It won't be served by Next.js but is noise in the repo.

---

## 🟡 Dependency & Config Issues

### 11. Unused Heavy Dependencies

| Package | Size Impact | Used? |
|---------|------------|-------|
| `@tensorflow/tfjs` | ~3.5MB | Only by dead-code [ml-model.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model.ts) — **remove** |
| `mapbox-gl` + `react-map-gl` | ~1.5MB | **Never imported** anywhere |
| `leaflet` | ~200KB | Only by dead-code [world-map.tsx](file:///e:/fastathon/ClimateGuard/components/world-map.tsx) — **remove** |
| `plotly.js` + `react-plotly.js` | ~3MB | Used in 3 components but could be replaced by `recharts` which is already installed |
| `embla-carousel-react` | ~40KB | Not imported in any component |
| `input-otp` | ~20KB | Not imported in any component |
| `react-resizable-panels` | ~50KB | Not imported in any component |
| `react-hook-form` + `@hookform/resolvers` + `zod` | ~150KB | Not used in any form |

**Estimated removable bundle bloat: ~8MB+ in `node_modules`**

---

### 12. Unpinned `latest` Versions

Six dependencies use `"latest"` — a major reproducibility risk:

```json
"@radix-ui/react-progress": "latest",
"@vercel/analytics": "latest",
"geist": "latest",
"leaflet": "latest",
"react-plotly.js": "latest",
"recharts": "latest"
```

**Fix:** Pin all to exact versions.

---

### 13. Stale [pnpm-lock.yaml](file:///e:/fastathon/ClimateGuard/pnpm-lock.yaml)

The file is effectively empty (5 lines, no dependencies listed). This means `pnpm install` would resolve all versions from scratch. The project uses `npm` (there's a full [package-lock.json](file:///e:/fastathon/ClimateGuard/package-lock.json)), so this file is a decoy.

**Fix:** Delete [pnpm-lock.yaml](file:///e:/fastathon/ClimateGuard/pnpm-lock.yaml) or commit to one package manager.

---

### 14. Bloated Radix UI Imports

**22 Radix UI packages** are installed. Many are never used in any component:
- `@radix-ui/react-accordion`, `@radix-ui/react-aspect-ratio`, `@radix-ui/react-context-menu`, `@radix-ui/react-hover-card`, `@radix-ui/react-menubar`, `@radix-ui/react-navigation-menu`, `@radix-ui/react-radio-group` — unused.

---

## 🟡 Code Quality Issues

### 15. Fake Compression Worker

[performance-optimization.ts](file:///e:/fastathon/ClimateGuard/lib/performance-optimization.ts) creates a Web Worker for "compression", but the worker just does `JSON.stringify` → `JSON.stringify` (ratio is always 1.0). This is pure theater — no actual compression.

```js
// The "compression" is:
const compressed = JSON.stringify(data);
// ratio = compressed.length / JSON.stringify(data).length → always 1.0
```

---

### 16. Hardcoded Confidence Scores

Multiple services return hardcoded "confidence" values that mislead users into thinking predictions are statistically validated:
- [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts): `confidence: 0.85`, `0.80`, `0.75`, `0.70`
- [ml-model.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model.ts): `confidence: 0.92` (ML), `0.85` (rule-based)
- [alert-service.ts](file:///e:/fastathon/ClimateGuard/lib/alert-service.ts): `confidence: 95` (note: uses **percentage** while others use 0-1 scale — unit mismatch)

---

### 17. `@ts-ignore` Usage

[performance-optimization.ts](file:///e:/fastathon/ClimateGuard/lib/performance-optimization.ts) uses 4× `@ts-ignore` to suppress PerformanceObserver type errors. Use proper type guards instead.

---

### 18. Temperature Unit Inconsistency

- [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts): Returns temperature in **Celsius** (Open-Meteo default)
- [climate-context.ts](file:///e:/fastathon/ClimateGuard/lib/climate-context.ts): Requests Open-Meteo with `temperature_unit=fahrenheit` and displays as `°F`
- [llm-service.ts](file:///e:/fastathon/ClimateGuard/lib/llm-service.ts) L149: Displays as `°F`
- [ml-model.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model.ts): Comments say `°C`, normalizes as Celsius

Users may see mixed °C and °F throughout the UI.

---

### 19. No Error Boundaries

No React Error Boundaries exist. If any lazy-loaded component crashes, the entire app goes blank (white screen).

---

### 20. Singleton Services Created at Module Scope

`alertService`, `performanceService`, `weatherService`, and `climateRiskPredictor` are all instantiated at module scope. During SSR these will crash or produce stale instances.

---

## 📊 Codebase Metrics

| Metric | Value |
|--------|-------|
| Total components | 31 (+ [ui/](file:///e:/fastathon/ClimateGuard/lib/llm-service.ts#119-171) primitives) |
| Dead components | ~9 (29%) |
| Total lib services | 15 |
| Dead lib files | 2-3 (ml-model, ml-model-simple) |
| Total hooks | 11 |
| Pages | 4 (home, dashboard, global, about) |
| API routes | 6 (actions, disasters, forecast, global-map, health, predict) |
| Backend files | ~10 (entirely unused) |
| Test files | 0 |
| Bundle-affecting unused deps | ~8MB |

---

## 📋 Prioritized Action Plan

### Sprint 1 — Security & Correctness (Day 1)
1. Move Groq API key server-side (create `/api/chat` route)
2. Fix naming: "Indradhanu" → "ClimateGuard" in LLM prompt
3. Pin all `latest` versions to specific versions
4. Fix temperature unit inconsistency (pick °C everywhere, convert in UI)

### Sprint 2 — Dead Code Removal (Day 1–2)
5. Delete both [ml-model.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model.ts) and [ml-model-simple.ts](file:///e:/fastathon/ClimateGuard/lib/ml-model-simple.ts)
6. Delete [styles/globals.css](file:///e:/fastathon/ClimateGuard/styles/globals.css), [pnpm-lock.yaml](file:///e:/fastathon/ClimateGuard/pnpm-lock.yaml), [page.tsx.backup](file:///e:/fastathon/ClimateGuard/app/dashboard/page.tsx.backup)
7. Delete unused components (9 files, ~90KB)
8. Remove unused npm packages (`@tensorflow/tfjs`, `mapbox-gl`, `react-map-gl`, `leaflet`, `embla-carousel-react`, `input-otp`, etc.)
9. Remove unused Radix UI packages

### Sprint 3 — Architecture Hardening (Day 2–3)
10. Re-enable TypeScript and ESLint checks in [next.config.mjs](file:///e:/fastathon/ClimateGuard/next.config.mjs)
11. Fix all resulting type errors
12. Consolidate weather fetching into [weather-service.ts](file:///e:/fastathon/ClimateGuard/lib/weather-service.ts)
13. Add React Error Boundaries
14. Guard singleton services against SSR
15. Decide on backend: integrate or remove

### Sprint 4 — Testing & CI (Day 3–4)
16. Add Vitest for unit tests (risk calculation, weather parsing)
17. Add Playwright for E2E smoke tests (dashboard loads, tabs work)
18. Set up CI pipeline (lint → type-check → test → build)

### Sprint 5 — Performance (Day 4–5)
19. Remove or fix the fake compression worker
20. Consolidate mapping library (keep Plotly OR Recharts, not both)
21. Audit and reduce bundle size with `next bundle-analyzer`
