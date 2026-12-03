# Multi-Agent Negotiation Simulator

An AI-driven full-stack negotiation simulation and training platform where autonomous intelligent agents—or a human participant via text or voice in Practice Mode—negotiate multi-issue agreements across structured business scenarios with live ZOPA analytics, deadlock detection, post-interaction coaching, and multi-session performance tracking.

[![React](https://img.shields.io/badge/React-19.2.8-61DAFB.svg)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-8.3.0-646CFF.svg)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.3.3-38B2AC.svg)](https://tailwindcss.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-009688.svg)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.11+-3776AB.svg)](https://www.python.org/)
[![Backend Tests](https://img.shields.io/badge/Backend_Tests-345%20Passed-10b981.svg)](#running-tests--checks)
[![Frontend Tests](https://img.shields.io/badge/Frontend_Tests-14%20Passed-10b981.svg)](#running-tests--checks)
[![Total Tests](https://img.shields.io/badge/Total_Tests-359%20Passed-10b981.svg)](#running-tests--checks)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Project Tracking & Quality Assurance Sheets

All project QA workbooks and Agile reports are available both **directly on GitHub (readable Markdown tables)** and as **downloadable Excel (`.xlsx`) workbooks**:

| Document | Online View (GitHub) | Original Workbook (`.xlsx`) |
| :--- | :--- | :--- |
| **Unit Test Plan (UTP Document)** | [Open Unit Test Plan (UTP Document)](docs/unit_test_plan.md) | [Download `Unit_Test_Plan_3.xlsx`](Unit_Test_Plan_3.xlsx?raw=true) |
| **Final Agile Report** | [Open Final Agile Report](docs/agile_report.md) | [Download `Multi_Agent_Negotiation_Simulator_Final_Agile_Report.xlsx`](Multi_Agent_Negotiation_Simulator_Final_Agile_Report.xlsx?raw=true) |
| **Defect Tracking Sheet** | [Open Defect Tracking Sheet](docs/defect_tracker.md) | [Download `Defect_Tracker_Template_v0_team4_formatted.xlsx`](Defect_Tracker_Template_v0_team4_formatted.xlsx?raw=true) |

---

## Table of Contents

- [Project Tracking & Quality Assurance Sheets](#project-tracking--quality-assurance-sheets)
- [Project Description](#project-description)
- [Application Screenshots](#application-screenshots)
- [System Architecture & Workflow](#system-architecture--workflow)
- [Milestone Modules & Task Breakdown](#milestone-modules--task-breakdown)
- [Core Features](#core-features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Environment Variables](#environment-variables)
- [Running Tests & Checks](#running-tests--checks)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Scoring, Concession & Deadlock Logic](#scoring-concession--deadlock-logic)
- [Documentation](#documentation)
- [Troubleshooting](#troubleshooting)
- [About & License](#about--license)

---

## Project Description

Negotiation is a critical skill across procurement, compensation discussions, hiring, and cross-functional budget allocation, yet realistic and repeatable practice environments are hard to access.

The **Multi-Agent Negotiation Simulator** models realistic multi-party bargaining with configurable behavioral archetypes (`Aggressive`, `Collaborative`, `Risk-Averse`), hard reservation boundaries, and Zone of Possible Agreement (**ZOPA**) tracking. Users can watch autonomous **AI vs AI** negotiations unfold turn by turn or step directly into the seat via **Human vs AI Practice Mode** (using structured text or browser voice input), then review post-negotiation quality scores, cognitive/sentiment trajectories, tactical coaching recommendations, and cross-session analytics.

The platform runs seamlessly **with or without an external LLM API key**: when no key is configured (or `LLM_ENABLED=false`), the deterministic Python rule-based engine and counteroffer evaluator power every turn offline with zero external latency.

---

## Application Screenshots

### Negotiation Studio & Arena

| Scenario Selection | AI vs AI Simulation Mode |
| :---: | :---: |
| ![Scenario Selection](docs/screenshots/scenario_selection.png) | ![Simulation Mode](docs/screenshots/simulation_mode.png) |
| **Practice Mode (Human vs AI)** | **Round Metrics & Analytics** |
| ![Practice Mode](docs/screenshots/practice_mode.png) | ![Round Metrics](docs/screenshots/round_metrics.png) |

<p align="center">
  <strong>Final Negotiation Outcome &amp; Summary</strong><br/>
  <img src="docs/screenshots/final_result.png" alt="Final Result" width="75%" />
</p>

### Performance Dashboard (Milestone 4 Analytics)

| Dashboard Overview (KPIs, Trajectory, Quality &amp; Sentiment Wave) |
| :---: |
| ![Performance Dashboard Overview](docs/screenshots/dashboard_overview.png) |

| Sessions Table | Scenario Win-Rates, Deadlock Heatmap &amp; Personality Matrix |
| :---: | :---: |
| ![Performance Dashboard Sessions](docs/screenshots/dashboard_sessions.png) | ![Performance Dashboard Scenarios](docs/screenshots/dashboard_scenarios.png) |

---

## System Architecture & Workflow

```mermaid
flowchart LR
    subgraph FE["Frontend · React 19 + Vite + Tailwind CSS"]
        direction TB
        SEL[Scenario Selection] --> CFG[Agent Configuration] --> AR[Negotiation Arena]
        AR --- HIP[Practice Mode Input<br/>+ Web Speech Voice]
        AR --- PIS[Post-Interaction<br/>Summary Modal]
        DASH[Performance<br/>Dashboard]
    end

    subgraph BE["Backend · FastAPI + Uvicorn"]
        direction TB
        API1[/config & validate/]
        API2[/orchestrator<br/>run · step · human-turn<br/>check-deadlock/]
        API3[/summary/]
        API4[/analytics & demo-sessions/]
        API5[/auth SQLite/]
    end

    subgraph CORE["Negotiation Core · Python"]
        direction TB
        VAL[validation.py]
        ORC[orchestrator.py] --> ENG[llm_engine.py] --> CO[counteroffer.py]
        ORC --> DL[deadlock.py]
        DL -. active resolution .-> ENG
        SUM[summary_agent.py] --> SCR[scoring_engine.py]
        SUM --> SEN[sentiment_agent.py]
        ANA[analytics.py]
    end

    subgraph EXT["Persistence & External Services"]
        direction TB
        FB[(Firebase Auth<br/>Email / Google OAuth)]
        SB[(Supabase PostgreSQL<br/>RLS History)]
        DB[(SQLite auth_db.py<br/>& Browser localStorage)]
        LLM[(Groq / OpenAI-Compatible<br/>LLM API · Optional)]
    end

    CFG --> API1 --> VAL
    AR --> API2 --> ORC
    PIS --> API3 --> SUM
    DASH --> API4 --> ANA
    API4 --> ORC
    ENG -.-> LLM
    FE <--> FB
    AR -- signed-in run --> SB
    AR -- guest / offline --> DB
    DASH -- reads history --> SB
    DASH -- reads history --> DB
```

### Architecture Layers

| Layer | Responsibility | Key Files |
| :--- | :--- | :--- |
| **Presentation (Frontend)** | Landing, login, scenario selection, agent config studio, live arena, voice input, modals, and performance dashboard | `frontend/src/App.jsx`, `frontend/src/components/*.jsx` |
| **API Gateway (Backend)** | REST endpoints, request/response schemas, CORS handling, Swagger docs | `backend/main.py`, `backend/routers/*.py`, `backend/schemas.py` |
| **Negotiation Core** | Turn loop orchestration, LLM reasoning + rule-based fallback, counteroffer evaluation, deadlock resolution ladder | `backend/orchestrator.py`, `backend/llm_engine.py`, `backend/counteroffer.py`, `backend/deadlock.py` |
| **Insights & Analytics** | Quality scoring rubric, sentiment/cognitive trajectory modeling, coaching recommendations, macro analytics | `backend/summary_agent.py`, `backend/scoring_engine.py`, `backend/sentiment_agent.py`, `backend/analytics.py` |
| **Auth & Persistence** | Firebase Email/Google sign-in, Supabase PostgreSQL (RLS) history, local SQLite & `localStorage` fallback | `frontend/src/services/firebase.js`, `frontend/src/services/supabase.js`, `backend/auth_db.py`, `supabase_schema.sql` |

---

## Milestone Modules & Task Breakdown

### Milestone 1: Foundation, Scenarios & Agent Configuration
- **Pre-Built Business Scenarios (`scenarios/`):**
  - **Vendor Pricing (`vendor_pricing`):** Procurement Manager (`Buyer`, max `40,000 INR`, target `≤ 37,000 INR`) vs Sales Representative (`Vendor`, min `35,000 INR`, target `≥ 38,000 INR`) over unit `price`.
  - **Job Offer (`job_offer`):** Software Developer Candidate (`min 12 LPA`, `min 2 remote_days/week`) vs Engineering Hiring Manager (`max 15 LPA`, `max 3 remote_days/week`) across `salary` and `remote_days`.
  - **Project Budget Allocation (`project_budget_allocation`):** Project Manager (`min 60 lakh INR` allocation, `max 100 lakh INR` total budget) vs Finance Manager (`max 80 lakh INR` allocation, `max 100 lakh INR` total budget) across `project_allocation` and `total_budget`.
- **Strategic Personality Archetypes (`scenarios/personalities.json`):**
  - **Aggressive:** Anchors far beyond target; holds firm with small, late concessions.
  - **Collaborative:** Moderately beyond target; follows steady, reciprocal concessions.
  - **Risk-Averse:** Anchors close to target; concedes early to secure agreement quickly.
- **Configuration Validation (`backend/validation.py`):** Runs pre-flight checks on agent roles, goals, numeric limits, ZOPA consistency, `max_rounds`, and deadlock settings before entering the arena.

### Milestone 2: Orchestrator, Reasoning Engine & Counteroffer Module
- **Turn-Taking Orchestrator (`backend/orchestrator.py`):** Manages alternating round-robin turns (`accept`, `counter`, `reject`), history replay, Practice Mode pause (`waiting_for_human`), and terminal status evaluation.
- **LLM Reasoning Engine (`backend/llm_engine.py`):**
  - Generates structured JSON turns (`agent_id`, `round`, `action`, `offer`, `reasoning`, `stance`).
  - Integrates with any OpenAI-compatible chat API (Groq by default) with automatic retry on rate limits (`429`) and **automatic rule-based fallback** when no key is set or the API fails.
  - Enforces strict guardrails: prevents invalid actions, boundary violations, backtracking on concessions, accepting empty offers, or walking away from valid deals.
- **Counteroffer & Concession Evaluator (`backend/counteroffer.py`):** Scenario-aware offer evaluator that scores incoming offers and computes feasible counteroffers aligned with agent limits and time pressure.

### Milestone 3: Live Negotiation Arena, Practice Mode, Deadlock & Auth
- **Negotiation Arena (`frontend/src/components/NegotiationArena.jsx`):**
  - Step-by-step (`POST /api/orchestrator/step`) or full automated (`POST /api/orchestrator/run`) simulation modes.
  - Live transcript bubbles, round/turn metrics, ZOPA tracking, payload inspector modal, and outcome banners.
- **Interactive Practice Mode (`backend/routers/orchestrator.py`, `frontend/src/components/HumanInputPanel.jsx`):**
  - Take either negotiating seat against the AI (`POST /api/orchestrator/human-turn`) with server-side validation of counteroffer boundaries.
  - Supports **Web Speech API Voice Input** (`VoiceInputController.jsx`) in compatible browsers (Chrome/Edge) with seamless text fallback.
- **Deadlock Detection & Resolution Ladder (`backend/deadlock.py`):**
  - Automatically detects `same_position`, `repeated_rejection`, `stall`, and `max_rounds` impasses after every turn.
  - Executes a 4-level progressive resolution ladder: `suggest_compromise` → `modify_stance` → `trigger_final_round` → `declare_breakdown`.
- **Authentication & History (`firebase.js`, `supabase.js`, `backend/auth_db.py`):**
  - Firebase Email/Password sign-up/sign-in, Google OAuth, password reset, and Remember Me persistence.
  - Supabase PostgreSQL history with Row-Level Security (`supabase_schema.sql`), plus local SQLite and `localStorage` fallback.

### Milestone 4: Post-Interaction Summary, Scoring, Sentiment & Performance Dashboard
- **Post-Interaction Summary Agent (`backend/summary_agent.py`, `POST /api/summary`):** Generates an executive narrative, outcome metrics, sentiment journey, and personalized coaching recommendations inside `PostInteractionSummaryModal.jsx`.
- **Resolution Quality Scoring Engine (`backend/scoring_engine.py`):** Computes a `0–100` quality score across four weighted metrics (`Surplus Efficiency 30%`, `Concession Reciprocity 25%`, `Pacing & Efficiency 25%`, `Boundary Safety 20%`) with tier classification (`High-Friction Agreement`, `Impasse / High Friction Resolution`, etc.).
- **Sentiment & Cognitive Trajectory (`backend/sentiment_agent.py`):** Mines lexical cues and classifies each turn into `Confidence / Dominance`, `Collaboration / Empathy`, or `Urgency / Anxiety` with normalized intensity scores (`0.0–1.0`) and tactical coaching takeaways.
- **Multi-Session Analytics & Performance Dashboard (`backend/analytics.py`, `PerformanceDashboard.jsx`):**
  - Provides **Overview**, **Sessions**, and **Scenarios** tabs with filters for data source (`My sessions` vs deterministic 30-session `Demo dataset`), scenario, mode, outcome, and personality.
  - Visualizes 8 KPI tiles, outcome & deadlock-trigger donuts, Concession Trajectory Curve with ZOPA band, Sentiment Wave, Scenario Win-Rate bars, Deadlock Heatmap, 3×3 Personality Pairings matrix, and data-backed Key Insights.

---

## Core Features

- **Dual Arena Modes:** Autonomous **AI vs AI Simulation** (step-by-step or full loop) and **Human vs AI Practice Mode** with text & voice dictation.
- **3 Multi-Issue Scenarios:** Vendor Pricing (`price`), Job Offer (`salary`, `remote_days`), and Project Budget Allocation (`project_allocation`, `total_budget`).
- **Offline-First Reasoning:** OpenAI-compatible LLM integration (Groq default) paired with a deterministic rule-based concession engine and strict boundary guardrails.
- **4-Step Deadlock Resolution Ladder:** Detects stalls, repeated rejections, same-position loops, and round exhaustion, mediating compromises before declaring breakdown.
- **4-Factor Quality Scoring & Coaching:** `0–100` resolution quality rubric, cognitive/sentiment wave analysis, and personalized agent feedback.
- **Cross-Session Performance Dashboard:** Tracks agreement rates, mediator rescue rates, ZOPA value share, concession trajectories, and personality pairing matrices.
- **Light & Dark Theme + Cloud/Local Sync:** Responsive UI with Firebase Auth, Supabase PostgreSQL (RLS), SQLite, and browser `localStorage` persistence.

---

## Tech Stack

| Layer | Technologies | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React `19.2.8`, Vite `8.3.0`, Tailwind CSS `4.3.3`, Lucide React `1.59.0` | Interactive UI, negotiation arena, voice input, SVG charts, modals & theme context |
| **Backend** | Python `3.11+`, FastAPI `0.110+`, Uvicorn `0.29+`, Pydantic, HTTPX `0.27+` | REST API, scenario loading, validation, turn orchestration, analytics & LLM HTTP calls |
| **AI / Logic** | Groq / OpenAI-compatible Chat API, Rule-Based Concession Engine | Agent reasoning, counteroffer evaluation, guardrails, and deterministic fallback |
| **Auth** | Firebase Authentication (`firebase 13.4.0`) | Email/Password, Google Sign-In, password reset, Remember Me persistence |
| **Database** | Supabase PostgreSQL (`@supabase/supabase-js 2.118.0`) & SQLite (`backend/auth_db.py`) | Cloud & local persistence for simulation history and user profiles |
| **Testing & Lint** | Pytest `8.0+`, Node `node:test`, ESLint `10.10.0` | Backend API/engine unit & integration tests, frontend unit tests & linting |

---

## Prerequisites

- **Python:** `3.11+` (with `pip`)
- **Node.js:** `18+` or `20+` (with `npm`)
- **Git**

```bash
python --version
node -v
npm -v
```

---

## Quick Start

### 1. Clone the Repository
```bash
git clone https://github.com/Sathish-thirumani/Multi-Agent-Negotiation-Simulator.git
cd Multi-Agent-Negotiation-Simulator
```

### 2. Backend Setup (Python / FastAPI)
```bash
pip install -r backend/requirements.txt
cp .env.example .env   # On Windows PowerShell: copy .env.example .env
python -m backend.server
```
- Backend API runs at `http://127.0.0.1:8000`
- Interactive Swagger docs available at `http://127.0.0.1:8000/docs`

### 3. Frontend Setup (React / Vite)
Open a second terminal:
```bash
cd frontend
npm install
cp .env.example .env.local   # On Windows PowerShell: copy .env.example .env.local
npm run dev
```
- Frontend runs at `http://localhost:5173`

### 4. Optional Cloud Services
- **Groq / OpenAI LLM:** Add `LLM_API_KEY` to root `.env`. Without a key (or with `LLM_ENABLED=false`), the backend automatically runs its rule-based engine.
- **Firebase Auth:** Enable **Email/Password** and **Google** in Firebase Console → Authentication → Sign-in method, ensure `localhost` is in **Authorized domains**, and set `VITE_FIREBASE_*` in `frontend/.env.local`.
- **Supabase History:** Run [`supabase_schema.sql`](supabase_schema.sql) in the Supabase SQL Editor and set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` in `frontend/.env.local` (see [`docs/supabase_setup.md`](docs/supabase_setup.md)).

---

## Environment Variables

### Root `.env` (Backend & LLM Engine)
See [`.env.example`](.env.example):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `LLM_API_KEY` | *(empty)* | API key for Groq (default) or any OpenAI-compatible provider (`GROQ_API_KEY` / `OPENAI_API_KEY` also supported) |
| `LLM_BASE_URL` | `https://api.groq.com/openai/v1` | OpenAI-compatible API base URL (e.g. `https://api.openai.com/v1`) |
| `LLM_MODEL` | `openai/gpt-oss-120b` | Model name (e.g. `gpt-4o-mini` for OpenAI) |
| `LLM_TEMPERATURE` | `0.4` | Sampling temperature |
| `LLM_TIMEOUT` | `30` | HTTP request timeout in seconds |
| `LLM_MAX_TOKENS` | `1500` | Maximum completion tokens |
| `LLM_ENABLED` | `true` | Set to `false` to force the rule-based engine even when a key is present |
| `API_HOST` | `127.0.0.1` | FastAPI server bind host (optional) |
| `API_PORT` | `8000` | FastAPI server port (optional) |
| `API_RELOAD` | `true` | Enable Uvicorn auto-reload (optional) |
| `AUTH_DB_PATH` | `backend/app_data.db` | Custom SQLite database file path (optional) |

### `frontend/.env.local` (Frontend Vite Client)
See [`frontend/.env.example`](frontend/.env.example):

| Variable | Default | Description |
| :--- | :--- | :--- |
| `VITE_API_URL` | `http://127.0.0.1:8000` | Backend FastAPI base URL |
| `VITE_BACKEND_URL` | *(empty)* | Fallback backend URL if `VITE_API_URL` is unset |
| `VITE_SUPABASE_URL` | *(empty)* | Supabase Project URL (`https://<project-id>.supabase.co`) |
| `VITE_SUPABASE_ANON_KEY` | *(empty)* | Supabase `anon` / `publishable` key |
| `VITE_FIREBASE_API_KEY` | *(empty)* | Firebase Web API key |
| `VITE_FIREBASE_AUTH_DOMAIN` | *(empty)* | Firebase Auth domain (`<project-id>.firebaseapp.com`) |
| `VITE_FIREBASE_PROJECT_ID` | *(empty)* | Firebase Project ID |
| `VITE_FIREBASE_STORAGE_BUCKET` | *(empty)* | Firebase Storage bucket |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | *(empty)* | Firebase Cloud Messaging sender ID |
| `VITE_FIREBASE_APP_ID` | *(empty)* | Firebase Web App ID |
| `VITE_FIREBASE_MEASUREMENT_ID` | *(empty)* | Google Analytics / Measurement ID (optional) |

> **Security:** `.env` and `*.local` (`frontend/.env.local`) are ignored by Git—never commit real API keys.

---

## Running Tests & Checks

### Backend Test Suite (345 Tests)
```bash
python -m pytest -v
```

| Test File | Tests | Coverage |
| :--- | :---: | :--- |
| `tests/test_api.py` | 69 | All REST endpoints, validation errors, config-to-orchestrator flow |
| `tests/test_llm_engine.py` | 69 | Strategy curves, prompts, JSON parsing, guardrails, fallback, accept rules |
| `tests/test_validation.py` | 69 | Config rules, limits, ZOPA overlap, max rounds, deadlock settings |
| `tests/test_deadlock.py` | 41 | Detection rules, 4-step ladder, engine follow-through, API |
| `tests/test_scoring.py` | 30 | 4-factor quality scoring, deadlock caps, tier labels, Practice Mode reciprocity |
| `tests/test_dashboard_analytics.py` | 16 | Record normalization, ZOPA value share, deadlock heatmap, matrix, demo dataset |
| `tests/test_sentiment.py` | 16 | Lexical cue mining, cognitive state classification, coaching recommendations |
| `tests/test_orchestrator.py` | 14 | Turn order, round limits, terminal end conditions |
| `tests/test_practice_mode.py` | 11 | Human turns, `waiting_for_human` state, practice deadlocks |
| `tests/test_summary_analytics.py` | 5 | Summary agent and baseline analytics |
| `tests/test_counteroffer.py` | 4 | Accept / counter / reject evaluation logic |
| `tests/test_auth_db.py` | 1 | Local SQLite auth & persistence |
| **Total Backend** | **345** | **All passing** |

### Frontend Tests, Lint & Build (14 Unit Tests)
```bash
cd frontend
node --test tests/practiceSession.test.js   # 14 passed
npm run lint                                # ESLint check (after npm install)
npm run build                               # Production Vite build (after npm install)
```

---

## API Reference

| Method | Endpoint | Purpose |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check (`{"status": "ok"}`) |
| `GET` | `/api/scenarios` | List all available scenarios |
| `GET` | `/api/scenarios/{scenario_id}` | Fetch scenario details and default agents |
| `GET` | `/api/personalities` | List personality archetypes (`Aggressive`, `Collaborative`, `Risk-Averse`) |
| `POST` | `/api/validate` | Validate a full negotiation configuration |
| `POST` | `/api/config` | Build and validate config from `scenario_id` + personality overrides |
| `POST` | `/api/orchestrator/run` | Execute a complete autonomous negotiation loop |
| `POST` | `/api/orchestrator/step` | Execute the next single turn (step-by-step arena) |
| `POST` | `/api/orchestrator/human-turn` | Submit a Practice Mode human turn and receive the AI reply |
| `POST` | `/api/orchestrator/check-deadlock` | Replay history and evaluate deadlock status / resolution step |
| `GET` | `/api/orchestrator/engine` | Inspect active engine mode (`llm` vs `rule-based`) |
| `POST` | `/api/summary` | Generate post-interaction summary, quality score, sentiment & recommendations |
| `GET` / `POST` | `/api/analytics` | Compute multi-session KPIs, win rates, heatmap & personality matrix |
| `GET` | `/api/analytics/demo-sessions` | Return 30 deterministic engine-played sessions for dashboard exploration |

---

## Project Structure

```text
Multi-Agent-Negotiation-Simulator/
├── .env.example                                              # Backend & LLM environment template
├── supabase_schema.sql                                       # Supabase PostgreSQL schema & RLS policies
├── orchestrator.py                                           # Root orchestrator entry point
├── Unit_Test_Plan_3.xlsx                                     # QA Unit Test Plan workbook
├── Multi_Agent_Negotiation_Simulator_Final_Agile_Report.xlsx # Agile sprint & delivery report
├── Defect_Tracker_Template_v0_team4_formatted.xlsx           # Defect tracking workbook
├── scenarios/
│   ├── personalities.json                                    # Personality archetype definitions
│   ├── vendor_pricing.json                                   # Vendor Pricing scenario
│   ├── job_offer.json                                        # Job Offer scenario
│   └── project_budget_allocation.json                        # Project Budget Allocation scenario
├── backend/
│   ├── main.py                                               # FastAPI app & CORS configuration
│   ├── server.py                                             # Uvicorn launcher (python -m backend.server)
│   ├── config.py                                             # Server host, port, and reload settings
│   ├── schemas.py                                            # Pydantic request/response models
│   ├── scenario_loader.py                                    # Scenario JSON loader & config builder
│   ├── validation.py                                         # Pre-flight configuration validator
│   ├── orchestrator.py                                       # Turn lifecycle, Practice Mode & end checks
│   ├── llm_engine.py                                         # LLM prompts, guardrails & rule-based fallback
│   ├── counteroffer.py                                       # Scenario-aware offer evaluator
│   ├── deadlock.py                                           # Stall/deadlock detection & 4-step ladder
│   ├── summary_agent.py                                      # Post-interaction summary generator
│   ├── scoring_engine.py                                     # 4-factor resolution quality scoring
│   ├── sentiment_agent.py                                    # Lexical cue & cognitive trajectory analyzer
│   ├── analytics.py                                          # Cross-session KPIs, heatmap & demo sessions
│   ├── auth_db.py                                            # Local SQLite persistence
│   ├── routers/                                              # FastAPI route modules
│   └── requirements.txt                                      # Python dependencies
├── frontend/
│   ├── .env.example                                          # Frontend Vite environment template
│   ├── package.json                                          # Node scripts & dependencies
│   ├── src/
│   │   ├── App.jsx                                           # Main app shell, navigation & auth state
│   │   ├── components/                                       # Arena, Config, HumanInput, Dashboard, Modals
│   │   ├── context/                                          # ThemeContext (dark/light mode)
│   │   ├── data/                                             # Local scenario & personality JSONs
│   │   └── services/                                         # api.js, firebase.js, supabase.js, practiceSession.js
│   └── tests/
│       └── practiceSession.test.js                           # Practice Mode unit tests (14 tests)
├── tests/                                                    # Pytest suite (345 tests across 12 modules)
└── docs/                                                     # Architecture, API, deadlock, testing & screenshot docs
```

---

## Scoring, Concession & Deadlock Logic

### 1. Resolution Quality Scoring (`backend/scoring_engine.py`)
Completed negotiations are scored on a `0–100` scale using four weighted components (`30 + 25 + 25 + 20 = 100`):

$$\text{Overall Score} = S_{\text{surplus}}\,(30\%) + S_{\text{reciprocity}}\,(25\%) + S_{\text{pacing}}\,(25\%) + S_{\text{safety}}\,(20\%)$$

- **Surplus Efficiency (30%):** Proximity of the final settlement to the midpoint of the feasible agreement zone (ZOPA).
- **Concession Reciprocity (25%):** Balance of counteroffer concessions made by both sides (excludes `accept`/`reject` actions; Practice Mode direct acceptance receives a `60%` baseline).
- **Pacing & Efficiency (25%):** Rewards reaching agreement efficiently within `max_rounds`.
- **Boundary Safety (20%):** Rewards settlements that stay safely within combined reservation limits.
- Non-accepted outcomes (`deadlock` / `rejected`) are capped below `40`; accepted outcomes scoring below `50` are labeled `High-Friction Agreement`.

### 2. Deadlock Detection & Resolution Ladder (`backend/deadlock.py`)
After every turn, the orchestrator checks for:
- `same_position`: Both agents repeated identical offers for `stall_rounds` (default `2`) consecutive rounds.
- `repeated_rejection`: One agent proposed the same terms `rejection_limit` (default `3`) times and was rejected each time.
- `stall`: Moves are smaller than `min_move_pct` (default `1%`) over `stall_rounds`.
- `max_rounds`: Round limit reached without agreement.

When triggered, the mediator advances one step at a time:
1. `suggest_compromise` — Proposes the midpoint between latest offers inside both agents' limits.
2. `modify_stance` — Closes half of the remaining gap and shifts stance to `flexible`.
3. `trigger_final_round` — Grants one final urgent turn per side to accept a valid offer or submit a best final offer.
4. `declare_breakdown` — Ends the negotiation with status `deadlock` (`resolution_outcome: "breakdown"`).

---

## Documentation

- [`docs/unit_test_plan.md`](docs/unit_test_plan.md) — Online readable view of the Unit Test Plan & Integration Testing cases
- [`docs/agile_report.md`](docs/agile_report.md) — Online readable view of the Product Backlog, Sprint Backlog, Stand-ups & Retrospections
- [`docs/defect_tracker.md`](docs/defect_tracker.md) — Online readable view of all logged defects and fixes
- [`docs/milestone4_report.md`](docs/milestone4_report.md) — Complete Milestone 1–4 architecture, data model, bugs fixed, and Performance Dashboard overview
- [`docs/Milestone4_Scoring_Testing_Report.md`](docs/Milestone4_Scoring_Testing_Report.md) — Scoring rubric verification and manual testing summary
- [`docs/Task4_Testing_Report.md`](docs/Task4_Testing_Report.md) — Arena, Practice Mode, and deadlock test report with screenshots
- [`docs/backend_api.md`](docs/backend_api.md) — Detailed backend endpoint contracts and validation behavior
- [`docs/llm_engine.md`](docs/llm_engine.md) — LLM engine setup, personality behavior, guardrails, and fallback rules
- [`docs/deadlock.md`](docs/deadlock.md) — Deadlock detection triggers, settings, and resolution ladder
- [`docs/supabase_setup.md`](docs/supabase_setup.md) — Supabase PostgreSQL table and RLS configuration guide

---

## Troubleshooting

- **Backend shows `"rule-based"` mode instead of `"llm"`:** Verify `.env` exists in the repository root with a valid `LLM_API_KEY` and `LLM_ENABLED=true`, then restart `python -m backend.server`.
- **CORS or API connection errors in the frontend:** Ensure the backend is running on `http://127.0.0.1:8000` and `VITE_API_URL` in `frontend/.env.local` matches it.
- **Voice Input button unavailable:** The browser Web Speech API (`SpeechRecognition`) is supported primarily in Chrome and Edge; other browsers automatically fall back to text input.
- **No Supabase or Firebase credentials configured:** Both are optional—the app automatically works using local guest history (`localStorage`) and local SQLite persistence.

---

## About & License

- **Repository:** [https://github.com/Sathish-thirumani/Multi-Agent-Negotiation-Simulator](https://github.com/Sathish-thirumani/Multi-Agent-Negotiation-Simulator)
- **License:** Licensed under the [MIT License](LICENSE).
