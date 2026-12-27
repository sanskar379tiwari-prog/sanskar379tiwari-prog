# Sanskar Tiwari

I like to build software with stacks I'm sometimes not familiar with ;) — figuring it out as I go, getting there.

2nd-year B.E. Electronics and Telecommunication Engineering (ETE) student at M.S. Ramaiah Institute of Technology (MSRIT), Bengaluru (2025–2029, expected). Currently getting through DSA in C++.

## Highlights

- **Ex Full-Stack SDE Intern, Sridattam** (Aug–Nov 2026) — Built a live e-commerce platform with the team (storefront, role-based admin portal, payments, automated invoices, and CI/CD).
- **Winner, HACKDAYS MSRIT** (Sep 2026) — 1st place among 500+ students (team of 3) with [LLM Router](https://github.com/sanskar379tiwari-prog/LLM_Router).
- **SIH 2026** — Shortlisted and nominated by MSRIT (Team 6th Sense, problem `SIH26143`) for [TIDELINE](https://github.com/sanskar379tiwari-prog/SIH-26-OILSPILL).
- **Leadership & Academics** — Vice Tech Head, IEEE CIS (Dec 2026–Present) · First-year CGPA: 9.22/10.

## Open Source

- **[pymeasure/pymeasure#1617](https://github.com/pymeasure/pymeasure/pull/1617)** (merged, Dec 2026) — Fixed the RigolDS1000Z oscilloscope trigger SCPI command and added tests.
- **OpenVINO** (new contributor, figuring out inference engines) — Two pull requests under review: [`#41273`](https://github.com/openvinotoolkit/openvino/pull/41273) (CPU constant in-place execution bug) and [`#41297`](https://github.com/openvinotoolkit/openvino/pull/41297) (PyTorch frontend `clamp` type alignment).

## Projects

### [LLM Router](https://github.com/sanskar379tiwari-prog/LLM_Router) · HACKDAYS MSRIT Winner (Team of 3)
- **Problem:** Sending every AI task to one big cloud model is slow, pricey, high-carbon, and risky for private data.
- **What it does:** Breaks a task into smaller subtasks, hides personal details before anything leaves the machine, and sends each step to a local or cloud model based on speed, accuracy, cost, energy, and carbon limits. Checks outputs before returning them, escalates only if the budget allows, and falls back to local models when offline (re-checking those choices after reconnect).
- **Stack:** TypeScript, Express, SQLite, Python (FastAPI, CodeCarbon, EcoLogits), Ollama, Gemini API, Next.js

### [Jarvis](https://github.com/sanskar379tiwari-prog/Jarvis) · Solo
- **Problem:** Letting an AI edit local files directly often leads to broken code or wrong paths.
- **What it does:** Turns plain-English requests into file actions in separate steps — understand intent, make a plan, check filenames, then execute. Blocks unsafe paths and protected files, checks Python and C/C++ syntax before saving, keeps short memory of recent tasks and files, and exposes sync, async, and OpenAI-compatible API endpoints.
- **Stack:** Python, FastAPI, Pydantic, Gemini API

### [TIDELINE](https://github.com/sanskar379tiwari-prog/SIH-26-OILSPILL) · SIH 2026, Shortlisted & Nominated by MSRIT (In Development)
- **Problem:** After an oil spill at sea, figuring out which ship caused it is slow because oil drifts with wind and currents.
- **What it does:** Aims to detect oil slicks in satellite radar images, trace the drift backward, and match the area against ship tracks (AIS) using H3 map hexagons to rank likely vessels. The public repo currently holds the interactive maritime map frontend with radar overlay, slick polygon, time slider, H3 corridor, and vessel tracks.
- **Stack:** React, TypeScript, Vite, MapLibre GL, Deck.gl, H3 (`h3-js`) · *Pipeline in dev: Python, U-Net/DeepLabv3+, OpenDrift*

### [Zero Gravity](https://github.com/sanskar379tiwari-prog/ZERO_GRAVITY) · 30-Hour Hackathon (Team of 3)
- **Problem:** Applying for different jobs with the same resume means your best relevant projects often get buried.
- **What it does:** Parses your GitHub profile (repos, READMEs, topics, and languages) via GraphQL along with your resume, fetches and ranks job listings, and tailors a separate resume for each job by picking the most relevant projects from your GitHub. Also drafts outreach emails and tracks applications.
- **Stack:** Python, FastAPI, GitHub GraphQL API, Gemini API, Next.js, TypeScript, Supabase

### [IEEE Aavishkaar 2026 Website](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-fe) · MSRIT TechFest
- Helped build the MSRIT TechFest website — landing page, event detail pages, and registration flow ([frontend](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-fe), [backend](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-be)).

### [Leadforces](https://github.com/sanskar379tiwari-prog/Leadforces) · 18-Hour Sprint (Team of 3)
- Voice AI sales qualification app that handles discovery calls, transcribes and scores leads live, and stores call summaries (Twilio, Deepgram, Gemini, Cartesia, Express, Supabase, React).

## How LLM Router Works

```mermaid
flowchart LR
    A["Input Task"] --> B["Redact PII & Split<br/>(redaction, decomposer)"]
    B --> C{"Online?"}
    C -->|No| D["Local Fallback<br/>(reconcile later)"]
    C -->|Yes| E["Cache, Score & Limits<br/>(Jev + 5 factors)"]
    D --> F["Run Model<br/>(Ollama / Gemini)"]
    E --> F
    F --> G["Carbon Sidecar<br/>(FastAPI)"]
    G --> H{"Verify Output"}
    H -->|Fail + budget| I["Escalate"]
    H -->|Fail + no budget| J["Fail Closed"]
    H -->|Pass| K["Rehydrate & Save<br/>(SQLite)"]
    I --> K
```

## Skills

I build by learning as I go — usually picking up whatever stack the problem needs and figuring it out with docs and AI coding tools.

- **Languages:** Python, C, C++, SQL
- **Currently figuring out:** Agent harnessing in existing software, inference engines (OpenVINO), DSA in C++
- **Used in projects:** TypeScript, JavaScript, FastAPI, Express, Next.js, NestJS, PostgreSQL, SQLite, Supabase, Docker, Git, GitHub Actions, Gemini API, Ollama

## Contact

- Email: [sanskar379tiwari@gmail.com](mailto:sanskar379tiwari@gmail.com)
- LinkedIn: [linkedin.com/in/sanskar-tiwari-24b826394](https://www.linkedin.com/in/sanskar-tiwari-24b826394)
- GitHub: [github.com/sanskar379tiwari-prog](https://github.com/sanskar379tiwari-prog)
- Instagram: [instagram.com/sanskar_its_me](https://www.instagram.com/sanskar_its_me)
