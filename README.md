# IMOVE — Multi-Agent Public Transit Trip Planner (Singapore)

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://imove-beta.vercel.app)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white)](backend/)
[![React + Leaflet](https://img.shields.io/badge/React%20%2B%20Leaflet-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black)](frontend/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20PostGIS-3ECF8E?style=for-the-badge&logo=supabase&logoColor=black)](supabase/migrations/)
[![Gemini AI](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://ai.google.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

> **Live Web Application (Vercel):** [https://imove-beta.vercel.app](https://imove-beta.vercel.app)

**IMOVE** is a multi-agent public transit trip planner built for travelers in Singapore. Users enter a list of attractions and trip duration, and receive a day-by-day transit itinerary—complete with transport modes, travel durations, fare estimates, interactive map routes, real-time disruption adaptation, and preference memory across trips.

---

## Multi-Agent Architecture

IMOVE separates deterministic geospatial routing from language-model reasoning with an explicit rule-based vs. LLM split across four agents (`backend/app/agents/`):

| Agent | File | Role & Core Capabilities |
| :--- | :--- | :--- |
| **Planning Agent** | `planning_agent.py` | Geocodes POIs via OneMap SLA, supports user-fixed or optimized stop ordering, generates day-by-day multi-modal MRT/bus itineraries with fare and time breakdowns, and flags soft scheduling conflicts. |
| **Adaptation Agent** | `adaptation_agent.py` | Runs background polling (`APScheduler`) and on-demand replanning: detects LTA DataMall service delays/disruptions, triggers weather-aware swaps (rain probability > 70% suggests indoor alternatives via PostGIS nearest-indoor lookup), and recalculates affected legs. |
| **Memory Agent** | `memory_agent.py` | Learns weighted user preferences from per-leg ratings and itinerary edits, persists preferences in Supabase for signed-in users, and supports guest mode without an account. |
| **Chat Agent** | `chat_agent.py` | Conversational trip assistant powered by Gemini 2.5 Flash grounded in the user's active itinerary and curated POI context. |

---

## Anti-Hallucination & Reliability Guardrails

| Condition | Enforced System Behavior |
| :--- | :--- |
| Attraction missing from curated dataset | Reports missing dwell-time metadata instead of fabricating visit durations. |
| OneMap returns no valid transit route | Reports unavailable public transit connection explicitly. |
| Estimated transit fare exceeds budget | Flags budget overrun and suggests itinerary adjustments. |
| LTA DataMall API unavailable | Surfaces graceful degradation warning while keeping core planning active. |
| Uncertain duration / fare estimate | Marks estimates explicitly (`~` / estimated indicator) in the UI. |

---

## Tech Stack & External APIs

| Layer | Technology |
| :--- | :--- |
| **Backend & Agent Orchestration** | Python, FastAPI, APScheduler (`backend/`) |
| **Frontend & Map Visualization** | React 18, Vite, TailwindCSS, Leaflet.js, Framer Motion (`frontend/`) |
| **Database, Auth & Spatial Queries** | Supabase (PostgreSQL + PostGIS + Row-Level Security + Realtime) |
| **LLM** | Google Gemini 2.5 Flash |
| **Deployment** | Vercel (Frontend via `frontend/vercel.json`), Render-ready FastAPI Backend |

### External Data & Transit APIs

| API | Purpose |
| :--- | :--- |
| **OneMap API (SLA)** | Singapore geocoding & multi-modal public transit routing |
| **LTA DataMall** | Real-time bus/MRT service status & disruption alerts |
| **OpenWeather API** | Forecast polling for weather-triggered indoor/outdoor adaptation |
| **data.gov.sg** | Curated Singapore POI coordinates & metadata |

---

## Repository Structure

```text
IMOVEV2/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI app + APScheduler polling lifecycle
│   │   ├── config.py            # Environment & API configuration
│   │   ├── database.py          # Supabase / database client setup
│   │   ├── agents/              # planning_agent, adaptation_agent, memory_agent, chat_agent
│   │   ├── routers/             # health, places, trips, alerts, transit, preferences, chat
│   │   ├── services/            # OneMap, LTA, OpenWeather, Gemini & fare calculation
│   │   ├── models/              # Pydantic contracts (trip, route, place, chat, preferences)
│   │   └── data/                # Curated Singapore POI datasets (places.json)
│   ├── tests/                   # 26 backend unit & integration test files (pytest)
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── components/          # Layout, map, planner, adaptation & auth components
│   │   ├── pages/               # Home, Planner & Trip pages
│   │   ├── hooks/               # Realtime alert & trip hooks
│   │   └── services/            # Centralized backend API clients
│   ├── package.json             # Vite + React + Vitest test suite (22 test files)
│   └── vercel.json              # Vercel SPA routing config
├── supabase/
│   └── migrations/              # 21 SQL migrations (schema, RLS, PostGIS, alerts, routes)
└── docs/                        # Design specs, plans & technical reports
```

---

## Local Setup & Testing

### 1. Backend (FastAPI + Pytest)

```bash
cd backend
python -m venv .venv
# Windows:
.\.venv\Scripts\activate
# macOS / Linux:
# source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
# Add your OneMap, LTA DataMall, OpenWeather, Gemini, and Supabase keys in .env

# Run tests
pytest -v

# Start API server -> http://localhost:8000/health
uvicorn app.main:app --reload
```

### 2. Frontend (React + Vite + Vitest)

> Live preview is deployed at [https://imove-beta.vercel.app](https://imove-beta.vercel.app).

```bash
cd frontend
npm install
cp .env.example .env
# Set VITE_API_BASE_URL and VITE_SUPABASE_URL in .env

# Run frontend test suite
npm test

# Start dev server -> http://localhost:5173
npm run dev
```

---

## Team Contributions

- **Backend Infrastructure & External APIs:** FastAPI service architecture, OneMap/LTA/OpenWeather/Gemini integrations, fare engine, and Supabase migrations.
- **Multi-Agent Logic:** Planning, Adaptation, Memory, and Chat agents with deterministic routing and fallback handling.
- **Frontend Core & Map UI:** Interactive trip builder, Leaflet transit map visualization, and Supabase Realtime disruption alerts.

---

## License

Distributed under the [MIT License](LICENSE).
