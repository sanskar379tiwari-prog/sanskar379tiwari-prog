# Sanskar Tiwari

I build AI agents and the pipelines around them — focused on routing, safety checks, and keeping things predictable.

2nd-year B.E. Electronics and Telecommunication Engineering (ETE) student at M.S. Ramaiah Institute of Technology (MSRIT), Bengaluru (2025–2029, expected).

## Highlights

- **Ex Full-Stack SDE Intern, Sridattam** (Aug–Nov 2026) — Built a live e-commerce platform with the team (storefront, role-based admin portal, payment flow, automated invoices, and CI/CD deployment).
- **Winner, HACKDAYS MSRIT** (Sep 2026) — Placed first among 500+ students (team of 3) with [LLM Router](https://github.com/sanskar379tiwari-prog/LLM_Router).
- **Open Source** — Merged fix in [pymeasure/pymeasure#1617](https://github.com/pymeasure/pymeasure/pull/1617) for the RigolDS1000Z oscilloscope trigger SCPI command, with tests (Dec 2026).
- **Leadership & Academics** — Vice Tech Head, IEEE CIS (Dec 2026–Present) · First-year CGPA: 9.22/10.

## Featured Projects

### [LLM Router](https://github.com/sanskar379tiwari-prog/LLM_Router) · HACKDAYS MSRIT Winner (Team of 3)
- **Problem:** Sending every AI task to one big cloud model is expensive, slow, high-carbon, and risky for private data.
- **What it does:** Splits a task into smaller subtasks, hides personal details (names, emails, phones, dates, IDs) before anything leaves the machine, and sends each step to either a local model or a cloud model based on latency, accuracy, cost, energy, and carbon limits. It checks outputs before returning them, escalates only when the budget allows, and falls back to local models when offline (re-checking those choices after reconnect).
- **My role:** Built the core pipeline, scoring and limit engine, privacy redaction and task splitting, carbon sidecar integration, and dashboard polish (12 of 23 commits).
- **Stack:** TypeScript, Express, SQLite, Python (FastAPI, CodeCarbon, EcoLogits), Ollama, Gemini API, Next.js

### [Jarvis](https://github.com/sanskar379tiwari-prog/Jarvis) · Solo
- **Problem:** Letting an AI edit local files directly often leads to broken code or wrong file paths.
- **What it does:** Turns plain-English requests into file actions in separate steps: understand intent, make a plan, check filenames, then run each step. Blocks unsafe paths and protected files, checks Python and C/C++ syntax before saving, keeps short memory of recent chats/tasks/workspace files, and exposes sync, async, and OpenAI-compatible API endpoints.
- **My role:** Solo project.
- **Stack:** Python, FastAPI, Pydantic, Gemini API

### [TIDELINE](https://github.com/sanskar379tiwari-prog/SIH-26-OILSPILL) · SIH 2026, Team Lead (In Development)
- **Problem:** After an oil spill at sea, finding the source ship is slow because oil drifts with wind and currents.
- **What it does:** Aims to detect oil slicks in satellite radar images, trace the drift backward, and match the area against ship tracks (AIS) using H3 map hexagons to rank likely vessels. The public repo holds the interactive maritime map frontend with radar overlay, slick polygon, time slider, H3 corridor, and vessel tracks.
- **My role:** Leading Team 6th Sense (college-nominated for SIH 2026, problem `SIH26143`); designed the H3 matching approach.
- **Stack:** React, TypeScript, Vite, MapLibre GL, Deck.gl, H3 (`h3-js`) · *Pipeline in development: Python, U-Net/DeepLabv3+, OpenDrift*

### [Zero Gravity](https://github.com/sanskar379tiwari-prog/ZERO_GRAVITY) · 30-Hour Hackathon (Team of 3)
- **Problem:** Searching for jobs, tailoring resumes, and tracking applications takes a lot of repetitive manual work.
- **What it does:** Reads a resume PDF, fetches jobs via JSearch, filters and ranks matches, generates job-specific tailored resumes and outreach email drafts, and saves applications to Supabase.
- **My role:** Pipeline fixes, RapidAPI/JSearch job discovery, Supabase tracking, frontend redesign, and application detail page (45 of 100 commits).
- **Stack:** Python, FastAPI, Gemini API, Next.js, TypeScript, Supabase

### Other Projects
- **[Leadforces](https://github.com/sanskar379tiwari-prog/Leadforces)** — Voice AI sales qualification app (team of 3, 18-hour sprint) with Twilio, Deepgram, Gemini, Cartesia, Express, Supabase, and React.
- **[jobwrap](https://github.com/sanskar379tiwari-prog/jobwrap)** — Web app that generates structured career roadmaps for tech roles (Node.js, Express, HTML/CSS/JS).
- **IEEE Aavishkaar 2026** — Co-built landing, event detail, and registration pages for RIT TechFest ([frontend](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-fe), [backend](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-be)).

## Architecture: LLM Router

Drawn from the implemented pipeline in `orchestrator/src/pipeline/runner.ts` and `sidecar/main.py`:

```mermaid
flowchart TD
    A["POST /api/tasks (Dashboard to Express API)"] --> B["Redact PII and Split Task<br/>(redaction.ts, decomposer.ts)"]
    B --> C["Check Connectivity and Grid Intensity<br/>(connectivity.ts, electricity-maps.ts)"]
    C -->|Offline| D["Offline Local Fallback<br/>(heuristic-router.ts)<br/>Mark needs_reconciliation"]
    C -->|Online| E{"PII subtask?"}
    E -->|Yes| F["Local Models Only<br/>(filterForPii)"]
    E -->|No| G["All Models Pool"]
    F --> H["Similarity Cache Check<br/>(similarity-cache.ts)"]
    G --> H
    H -->|Miss| I["Jev Routing Hint<br/>(integrations/jev.ts)"]
    H -->|Hit| J["5-Factor Scoring<br/>(latency, accuracy, cost, energy, carbon)"]
    I --> J
    J --> K["Constraint Check and Relaxation<br/>(accuracy floor, then latency, cost, carbon)"]
    D --> L["Run Selected Model"]
    K --> L
    L -->|Local| M["Ollama<br/>(phi3, deepseek-coder)"]
    L -->|Cloud, redacted| N["Gemini or Cloud Gateway"]
    M --> O["FastAPI Sidecar<br/>(/carbon/local: CodeCarbon and Grid)"]
    N --> P["FastAPI Sidecar<br/>(/carbon/cloud: EcoLogits)"]
    O --> Q{"Verify Output<br/>(local check or Jev at least 0.70)"}
    P --> Q
    Q -->|Fail, within budget| R["Escalate to Stronger Model<br/>(log escalation_events)"]
    Q -->|Fail, over budget| S["Fail Closed<br/>(status: failed)"]
    Q -->|Pass| T["Restore Placeholders Locally<br/>(rehydrateText)"]
    R --> T
    T --> U["Save to SQLite and Build Final Output<br/>(output-synthesizer.ts)"]
    S --> U
    D -.->|When back online| V["Reconciliation Pass<br/>(reconciliation.ts)"]
```

## Skills

I build most of my projects with AI coding tools. Here is where my own comfort level stands:

- **Main focus:** AI agent and harness design, model routing, working with LLM APIs (Gemini, Ollama)
- **Basic knowledge:** Python, C, C++, SQL
- **Currently learning:** agent memory, computer vision efficiency (for a review paper)
- **Used in projects (not deep expertise):** TypeScript, JavaScript, FastAPI, Express, Next.js, NestJS, PostgreSQL, SQLite, Supabase, Docker, Git, GitHub Actions

## Contact

- Email: [sanskar379tiwari@gmail.com](mailto:sanskar379tiwari@gmail.com)
- LinkedIn: [linkedin.com/in/sanskar-tiwari-24b826394](https://www.linkedin.com/in/sanskar-tiwari-24b826394)
- GitHub: [github.com/sanskar379tiwari-prog](https://github.com/sanskar379tiwari-prog)
- X: [twitter.com/playing_sanskar](https://twitter.com/playing_sanskar)
