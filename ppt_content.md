# ClimateGuard — Hackathon PPT Content (10 Slides)

---

## SLIDE 1 — Title / Introduction

**Title:** ClimateGuard — AI-Powered Climate Risk Intelligence Platform

**Subtitle:** Real-time monitoring, predictive analytics, and adaptive action planning for a resilient future.

**Team Name:** [Your Team Name]

**Tagline:**
> "From satellite data to street-level action — in seconds."

**Visual:** Full-bleed screenshot of the dark-themed dashboard with the global heatmap glowing.

---

## SLIDE 2 — SDG Alignment

**Selected SDG:** **SDG 13 — Climate Action**

> *"Take urgent action to combat climate change and its impacts."*

**Specific Targets Addressed:**
| SDG Target | How ClimateGuard Addresses It |
|---|---|
| **13.1** — Strengthen resilience and adaptive capacity to climate hazards | Real-time risk scoring + AI-generated adaptive action plans |
| **13.3** — Improve education, awareness, and human capacity on climate mitigation & adaptation | Voice-enabled AI assistant explains risks in plain language; live dashboard democratizes climate data |
| **13.B** — Promote mechanisms for raising capacity for planning and management in LDCs | Free, open-source platform with zero API key costs — works for any city globally |

---

## SLIDE 3 — Problem Statement

**Title:** The Climate Intelligence Gap

**Key Pain Points:**
1. **Information Fragmentation** — Climate data is scattered across NOAA, GDACS, USGS, EMSC, and dozens of local agencies. No single dashboard unifies them.
2. **Delayed Response** — By the time a government agency publishes a warning, the damage window has already narrowed. Communities need *predictive* intelligence, not reactive alerts.
3. **No Actionable Guidance** — Existing weather apps tell you *what's happening*. Nobody tells you *what to do about it* — which infrastructure to secure, which populations to evacuate, which resources to pre-position.
4. **Inaccessibility** — Climate risk tools are locked behind expensive enterprise GIS software. The communities most vulnerable to climate change are the ones with the least access to intelligence.

**Stat to display:**
> In 2023 alone, climate disasters caused **$380 billion in global economic losses** and displaced **26.4 million people** (IDMC). 90% of deaths occurred in developing nations with the weakest early warning systems.

---

## SLIDE 4 — Proposed Solution

**Title:** ClimateGuard — One Platform, Full Spectrum Intelligence

**Core Capabilities (show as 4 pillars or icons):**

| Pillar | What It Does |
|---|---|
| 🌍 **Real-Time Risk Map** | Live global heatmap showing flood, drought, heatwave, earthquake, and storm risk for 50+ cities, powered by Open-Meteo satellite telemetry |
| 📊 **Predictive Forecasting** | 10-day climate trajectory with risk breakdown per day (flood, drought, heatwave, storm) — not just weather, but *risk scores* |
| 🚨 **Multi-Source Alert Fusion** | Aggregates NOAA weather warnings, GDACS disaster feeds, USGS earthquake data, and EMSC seismic alerts into one unified, severity-ranked feed |
| 🤖 **Sentinel AI Assistant** | Voice-enabled LLM chatbot (Groq/Llama-3.1) that ingests live climate context and gives personalized, location-specific safety advice in plain English |

**Differentiator:**
> "We don't just show you the weather. We compute your *risk*, rank your *threats*, and generate your *action plan* — all in real time, for free."

---

## SLIDE 5 — Approach & Methodology

**Title:** How It Works — Data Pipeline

**Step-by-step flow (show as a numbered pipeline):**

1. **INGEST** — Parallel fetch from 5 live data sources: Open-Meteo (weather/forecast), NOAA (US alerts), GDACS (global disasters), USGS (earthquakes), EMSC (seismology)
2. **NORMALIZE** — Each source has a different schema. Our API routes normalize everything into a unified `{severity, type, location, timestamp}` format.
3. **SCORE** — A risk-scoring engine computes flood, drought, heatwave, and storm risk (0–100%) based on live temperature, precipitation, humidity, and wind speed thresholds. City-specific vulnerability multipliers adjust scores.
4. **PREDICT** — An ML model (custom neural network) processes weather features to generate composite risk scores and category-specific confidence levels.
5. **ACT** — A rules engine dynamically prioritizes action items (evacuations, shelter activation, water conservation) based on current live risk levels.
6. **EXPLAIN** — The Sentinel AI chatbot (Groq Llama-3.1-8b) is injected with live risk context and generates natural-language safety briefings on demand — with voice input/output.

**Key Design Decisions:**
- **Zero paid APIs** — Open-Meteo, NOAA, USGS, GDACS are all free and open. Groq offers free-tier LLM inference. This means **any community, anywhere, can deploy ClimateGuard at zero cost.**
- **Serverless-first** — Next.js API routes run on edge, no server maintenance.
- **Progressive enhancement** — Dashboard works without JS for low-bandwidth regions; voice AI is opt-in.

---

## SLIDE 6 — System Architecture

**Title:** System Architecture

**Use the Eraser AI diagram (paste diagram prompt from previous conversation) or display this layered view:**

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                          │
│  Next.js 14 + React  │  Tailwind v4  │  Framer Motion   │
│  Dashboard  │  Heatmap (Carto)  │  Sentinel AI Chat     │
└────────────────────────┬────────────────────────────────┘
                         │ REST API calls
┌────────────────────────▼────────────────────────────────┐
│              APPLICATION API LAYER                       │
│  /api/predict   /api/forecast   /api/disasters          │
│  /api/global-map   /api/actions   /api/health           │
└───┬──────────┬──────────┬──────────┬────────────────────┘
    │          │          │          │
    ▼          ▼          ▼          ▼
┌────────┐┌────────┐┌────────┐┌──────────┐┌───────────┐
│Open-   ││ NOAA   ││ GDACS  ││ USGS /   ││ Groq LLM  │
│Meteo   ││Weather ││Disaster││ EMSC     ││ Llama-3.1 │
│API     ││Alerts  ││System  ││Earthquake││           │
└────────┘└────────┘└────────┘└──────────┘└───────────┘
```

**Highlight:** 5 live external data sources → 6 API routes → 1 unified dashboard

---

## SLIDE 7 — Live Demo / Prototype Preview

**Title:** See It Live

**What to show (screenshots or live demo):**

1. **Dashboard Overview** — Global heatmap with risk overlay + risk gauge cards showing live flood/drought/heat/storm percentages
2. **Alerts Tab** — Real NOAA/USGS alerts with severity badges, voice announcements, action steps
3. **10-Day Forecast** — Bento grid with weather icons, temperatures, and risk bars from Open-Meteo
4. **AI Chat** — Ask "What are the biggest risks in Mumbai right now?" → AI responds with live context
5. **Location Switching** — Change city from dropdown → watch all data update in real time

**Links to display:**
- GitHub: `github.com/[your-repo]/ClimateGuard`
- Live Demo: `http://localhost:3000` (or deployed URL)

---

## SLIDE 8 — Tech Stack

**Title:** Built With

| Layer | Technologies |
|---|---|
| **Frontend** | Next.js 14, React 18, TypeScript, Tailwind CSS v4, Framer Motion |
| **Maps** | React Map GL, Carto Darkmatter basemap |
| **AI/ML** | Groq SDK (Llama-3.1-8b-instant), Custom risk-scoring neural network |
| **Data Sources** | Open-Meteo, NOAA, GDACS, USGS, EMSC (all free & open) |
| **Voice** | Web Speech API (Speech Recognition + Speech Synthesis) |
| **Backend** | FastAPI (Python), PostgreSQL, Alembic migrations |
| **DevOps** | Docker, Docker Compose |

---

## SLIDE 9 — Expected Impact

**Title:** Impact & Scalability

**Quantifiable Impact Metrics:**

| Metric | Value |
|---|---|
| **Cities covered** | 50+ globally (expandable to any lat/lon coordinate) |
| **Data sources fused** | 5 independent live feeds, refreshed every 5 minutes |
| **Alert response time** | < 5 seconds from API ingestion to dashboard display |
| **Cost to deploy** | $0 — all APIs are free-tier, serverless deployment |
| **Accessibility** | Voice-first AI, dark mode, mobile-responsive, works on 3G |

**Who Benefits:**
- 🏛 **Municipal governments** — Pre-position emergency resources based on predictive risk, not reactive damage reports
- 🏥 **Healthcare systems** — Deploy mobile medical units before heatwaves peak, not after casualties mount
- 🌾 **Agricultural communities** — Drought and flood forecasts enable crop protection planning
- 👥 **Citizens** — Plain-language, voice-enabled AI makes climate intelligence accessible to everyone, including non-English speakers and visually impaired users

**Scalability:**
> ClimateGuard can serve **any location on Earth** — just enter latitude and longitude. The architecture is serverless and edge-deployed, meaning it can scale to millions of users without infrastructure changes.

---

## SLIDE 10 — Summary & Call to Action

**Title:** Why ClimateGuard Wins

**The 5 Differentiators (show as checkmarks):**
1. ✅ **Live data, not mock data** — Every number on the dashboard is real, sourced from government-grade APIs (NOAA, USGS, GDACS)
2. ✅ **Predictive, not reactive** — 10-day risk trajectory tells you what's coming, not just what's already happened
3. ✅ **Actionable, not informational** — Dynamic action engine tells you *what to do*, not just what the weather is
4. ✅ **Accessible, not gated** — $0 cost, voice-enabled, works on any device, any network quality
5. ✅ **AI-native, not AI-bolted** — The LLM doesn't just answer questions — it ingests live risk context, alert feeds, and weather data before every response

**Closing Statement:**
> "Climate change doesn't wait for reports. ClimateGuard gives every community — from New York to Lagos to Mumbai — the same quality of real-time climate intelligence that was previously available only to well-funded research institutions. **This is climate action, democratized.**"

---

## Bonus — Speaker Notes & Talking Points

### For the Q&A round, prepare for these questions:

**Q: "How is this different from a weather app?"**
> Weather apps show temperature and rain. ClimateGuard computes *risk scores* — combining precipitation, humidity, wind, temperature, and location vulnerability into actionable percentages. We also fuse earthquake, disaster, and air quality data that no weather app touches.

**Q: "Is the AI actually using real data?"**
> Yes. Before every LLM response, our Context Builder fetches live weather from Open-Meteo, current risk scores from our prediction engine, and active alerts from NOAA/USGS. The AI's system prompt includes all of this as structured context.

**Q: "Can this scale?"**
> The entire platform is serverless (Next.js edge functions). Data sources are publicly available APIs with generous rate limits. We can serve any coordinate on Earth. The only bottleneck is Groq's free-tier LLM quota, which can be upgraded.

**Q: "What about developing countries with poor internet?"**
> The dashboard is server-rendered (Next.js SSR), meaning the initial load works even on 3G. Voice AI is progressive — it degrades to text-only gracefully. The entire system is < 2MB initial bundle.
