# Sanskar Tiwari

I like building software with stacks I don't always know yet ;) — read the docs, poke the code, figure it out. Getting there.

2nd-year B.E. ETE at MSRIT, Bengaluru (`2025–2029`) · First-year CGPA: `9.22/10` · Vice Tech Head, IEEE CIS

## Now

- Figuring out inference engines through open-source work in **OpenVINO**
- Building **TIDELINE** for SIH 2026 (shortlisted & nominated by MSRIT)
- Getting through **DSA in C++**
- Exploring how to build reliable agent harnesses around existing software

## Work & Wins

- **Ex Full-Stack SDE Intern, Sridattam** (`Aug–Nov 2026`) — Worked with the team on a live e-commerce platform: storefront, role-based admin portal, payments, automated invoices, and CI/CD.
- **1st Place, HACKDAYS MSRIT** (`Sep 2026`) — Won among 500+ students (team of 3) with [LLM Router](https://github.com/sanskar379tiwari-prog/LLM_Router).
- **SIH 2026 Nominee** — Shortlisted and nominated by MSRIT (Team 6th Sense, problem `SIH26143`).

## Open Source

- **OpenVINO** — Learning how inference engines work by digging into issues around CPU constant in-place execution and PyTorch `clamp` type handling.
- **PyMeasure** — Merged a fix for the RigolDS1000Z oscilloscope trigger SCPI command with tests ([`#1617`](https://github.com/pymeasure/pymeasure/pull/1617)).

## Projects

### [LLM Router](https://github.com/sanskar379tiwari-prog/LLM_Router) · HACKDAYS MSRIT Winner
Sending every prompt to one big cloud model is slow, pricey, and awkward for private data. This splits a task into smaller pieces, masks personal details locally, and picks a local or cloud model per step using speed, accuracy, cost, energy, and carbon limits. Checks outputs before returning them, escalates only if budget allows, and runs offline on local models (then re-checks those decisions when you're back online).

`TypeScript` · `Express` · `SQLite` · `FastAPI` · `CodeCarbon` · `EcoLogits` · `Ollama` · `Next.js`

```mermaid
flowchart LR
    A["Task"] --> B["Redact PII & Split"]
    B --> C{"Online?"}
    C -->|No| D["Local Fallback"]
    C -->|Yes| E["Cache, Score & Limits"]
    D --> F["Ollama / Cloud LLM"]
    E --> F
    F --> G["Carbon Sidecar"]
    G --> H{"Verify"}
    H -->|Fail + budget| I["Escalate"]
    H -->|Fail + no budget| J["Fail Closed"]
    H -->|Pass| K["Rehydrate & Save"]
    I --> K
```

### [Jarvis](https://github.com/sanskar379tiwari-prog/Jarvis) · Solo
First harness project I built, so it's a little dumb :). Didn't trust an LLM to edit local files directly, so I split it into stages: understand intent, make a plan, check paths, then execute. Blocks protected files, validates Python and C/C++ syntax before saving, keeps lightweight memory of recent tasks, and sits behind a FastAPI server with an OpenAI-compatible endpoint.

`Python` · `FastAPI` · `Pydantic`

### [Zero Gravity](https://github.com/sanskar379tiwari-prog/ZERO_GRAVITY) · 30-Hour Hackathon
Same resume for every job usually hides the projects that actually matter. Zero Gravity reads your GitHub (repos, READMEs, topics, languages) over GraphQL along with your resume, finds and ranks jobs, and builds a tailored resume for each one using the projects that fit best. Also drafts outreach emails and tracks applications.

`Python` · `FastAPI` · `GitHub GraphQL` · `Next.js` · `TypeScript` · `Supabase`

### [TIDELINE](https://github.com/sanskar379tiwari-prog/SIH-26-OILSPILL) · SIH 2026 (In Development)
Oil spills drift with wind and currents, so tracing them back to a ship is messy. The goal is to spot slicks in satellite radar, trace the drift backward, and match it against ship tracks (AIS) using H3 map hexagons. This repo currently holds the interactive maritime map (radar overlay, slick polygon, time slider, H3 corridor, vessel tracks).

`React` · `TypeScript` · `MapLibre GL` · `Deck.gl` · `H3` *(pipeline in dev: Python, U-Net/DeepLabv3+, OpenDrift)*

### [IEEE Aavishkaar 2026](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-fe) · MSRIT TechFest
Helped build the MSRIT TechFest website — landing page, event details, and registration flow ([frontend](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-fe), [backend](https://github.com/sanskar379tiwari-prog/IEEE-Aavishkaar-2026-be)).

<details>
<summary>More projects</summary>

- **[Leadforces](https://github.com/sanskar379tiwari-prog/Leadforces)** — Voice AI sales qualification app from an 18-hour sprint (team of 3). Calls, transcribes, scores leads live, and stores summaries. (`Twilio`, `Deepgram`, `Cartesia`, `Express`, `Supabase`, `React`)

</details>

## Stack

- **Languages:** Python, C, C++, SQL
- **Learning right now:** Agent harnessing in existing software, inference engines (OpenVINO), DSA in C++
- **Main tools used in projects:** Docker, Git, GitHub Actions, Ollama, FastAPI, Next.js, PostgreSQL, SQLite

## Find me

[Email](mailto:sanskar379tiwari@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sanskar-tiwari-24b826394) · [GitHub](https://github.com/sanskar379tiwari-prog) · [Instagram](https://www.instagram.com/sanskar_its_me)
