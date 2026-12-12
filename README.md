# KitchenGuard

**Hands-free food-safety inspections with a deterministic voice tool layer and persistent kitchen memory.**

[Live demo](https://kitchenguard01.vercel.app) · Built for the **AssemblyAI Voice Agent Hackathon**

![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)
![AssemblyAI](https://img.shields.io/badge/AssemblyAI-Streaming%20v3-5A67D8)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)

## Overview

KitchenGuard is a voice-first inspection workspace for commercial kitchens. An inspector speaks naturally while walking the line — “The walk-in refrigerator is six degrees” or “I moved the blue bucket next to the sink” — and each completed AssemblyAI transcript becomes a typed inspection action. The action is evaluated by a deterministic rules engine, written to the inspection record, and reflected in a persistent spatial-memory graph.

The app deliberately separates language from decisions. AssemblyAI handles speech-to-text, a keyword-and-regex intent parser maps the transcript to one of 18 typed tools, and the server executes that tool against fixed food-safety thresholds. Compliance is not decided by an LLM. The same input produces the same rule result, which is what makes the engine testable.

The frontend is a Next.js 14 App Router application with a route-handler backend. Inspection and memory state live in `data/kitchenguard-db.json`, written through a temporary file and atomic rename, with a browser localStorage fallback for the demo. A 10-step memory scenario, food-safety rule tests, and a production build all pass locally.

## Key Features

- **Hands-free voice loop.** The browser requests a short-lived AssemblyAI Streaming v3 token from a server route, captures mono microphone audio at 16 kHz, converts it to 16-bit PCM, and streams it over WebSocket. Completed turns are routed into the tool layer. Responses are spoken back through the browser Web Speech API. Without an API key, the app falls back to a seeded simulation transcript.

- **18 deterministic tools, not free-form model actions.** The tool registry covers starting an inspection, recording and correcting observations, completing checkpoints, flagging and resolving issues, querying missing checks, reviewing and finalizing an inspection, and six memory operations: remember, locate, reverse-locate, history, update, and search. Unknown tool names are rejected. Intent parsing is pattern-based, so unsupported phrasing returns a generic observation rather than being invented into a compliance decision.

- **Food-safety rules with hard thresholds.** Cold storage is limited to **5 °C**, freezers to **−18 °C**, quaternary sanitizer to **200–400 PPM**, and prepared-food labels to **7 days**. Raw poultry must sit below ready-to-eat food, and handwashing requires soap, paper towels, and warm water. Contradictory readings (4 °C followed by 6 °C) are surfaced for confirmation, “looks fine” does not satisfy a missing-evidence checkpoint, and duplicate open issues are suppressed.

- **Spatial memory with temporal answers.** Entity aliases such as “cooler” and “chiller” resolve to the walk-in refrigerator. When an item moves, the previous relation gets `validUntil` and `isCurrent: false`, a new current relation is written, and a `MEMORY_MOVED` event is appended. The assistant answers current location (“Where is the blue bucket?”), historical location (“Where was it before?”), reverse location (“What is under the refrigerator?”), and full-history questions. A moved item is not reported as still being in its old place.

- **Sign-off gate and audit trail.** Readiness combines verified checkpoints with penalties for open issues. Finalization is blocked by pending checkpoints, unresolved high or critical issues, or pending corrections; the review screen exposes an explicit **Manager Sign-off Override**. Corrections retain the previous value, reason, and timestamp, and inspection events record the change.

- **Inspection workspace.** The app includes a dashboard, inspection log and detail view, new-inspection flow, live voice workspace, pre-sign-off review, memory registry, issue tracker, compliance reports, rules editor, and settings. The `stitch-designs/` folder contains four static HTML design references; the React app adds custom motion components for the voice field, readiness counters, and issue reveals.

## Tech Stack & Architecture

| Layer | Implementation |
| --- | --- |
| Framework | Next.js 14.2.35 (App Router, Route Handlers) |
| UI | React 18.3.1, Tailwind CSS 3.4.19, Framer Motion 13.4.6, Lucide 1.48.0 |
| Language | TypeScript 5.9.3 with `strict: true` |
| Voice input | AssemblyAI Streaming v3, 16 kHz mono PCM over WebSocket |
| Voice output | Browser Web Speech API |
| State | Inspection service, deterministic rules engine, finite-state gates |
| Persistence | JSON file with temp-write plus rename; browser localStorage fallback |
| Tests | Standalone `tsx` scripts with Node assertions |
| Deployment | Vercel |

```mermaid
flowchart LR
    Mic["Kitchen microphone"] --> AAI["AssemblyAI Streaming v3<br/>16 kHz mono PCM"]
    AAI --> Turn["Completed transcript turn"]
    Turn --> Parser["Deterministic intent parser<br/>keywords + regex"]
    Parser --> API["POST /api/tools/execute"]
    API --> Tools["18 typed inspection tools"]
    Tools --> Rules["Rules engine<br/>temperature · sanitizer · storage · labels · hygiene"]
    Tools --> Inspect[("Inspection state<br/>data/kitchenguard-db.json")]
    Tools --> Memory[("Spatial memory<br/>entities · relations · events")]
    Rules --> Inspect
    Inspect --> UI["Next.js inspection workspace"]
    Memory --> UI
    UI --> Speech["Web Speech API<br/>spoken response"]
```

### Request flow

| Endpoint | Purpose |
| --- | --- |
| `GET /api/assemblyai/token` | Mints a 600-second streaming token. Returns a simulation token when `ASSEMBLYAI_API_KEY` is unset. |
| `POST /api/tools/execute` | Dispatches a typed tool call and returns a voice response, rule result, and updated inspection state. |
| `GET/POST /api/inspections` | Lists or creates inspections. |
| `GET/PATCH /api/inspections/[id]` | Reads or updates one inspection. |
| `POST /api/inspections/[id]/observations` | Records an observation outside the voice path. |
| `POST/PATCH /api/inspections/[id]/issues` | Flags or resolves an issue. |
| `POST /api/inspections/[id]/corrections` | Accepts or rejects a pending correction. |
| `GET /api/inspections/[id]/review` | Returns readiness and outstanding blockers. |
| `POST /api/inspections/[id]/finalize` | Runs the sign-off gate; accepts a manager override. |
| `GET/POST /api/memory` | Returns entities, relations, and events, or writes a memory record. |
| `POST /api/memory/query` | Runs locate, reverse, history, or search queries from text or structured actions. |
| `GET/PUT /api/rules/config` | Reads or changes rule thresholds at runtime. |

Rule changes made through `/api/rules/config` are held in module memory and reset when the server restarts.

## Project Structure

```text
KitchenGuard/
├── src/
│   ├── app/
│   │   ├── page.tsx                     Dashboard
│   │   ├── inspections/                 Log, detail, new, live, and review screens
│   │   ├── memory/                      Kitchen Memory Registry and query bar
│   │   ├── issues/                      Violation tracker
│   │   ├── reports/                     Compliance report view
│   │   ├── rules/                       Threshold configuration
│   │   ├── settings/
│   │   └── api/                         Token, inspections, tools, memory, rules
│   ├── components/
│   │   ├── inspections/                 Voice, transcript, checkpoint, and review UI
│   │   ├── dashboard/                   Overview and timeline
│   │   ├── issues/                      Issue list and drawer
│   │   ├── reports/
│   │   └── magic/                       Motion and number-ticker components
│   ├── hooks/
│   │   └── useVoiceAgent.ts             Mic capture, WebSocket, transcript, speech
│   └── lib/
│       ├── inspection/
│       │   ├── checkpoints/             Eight standard inspection checkpoints
│       │   ├── rules/                   Temperature, hygiene, sanitizer, storage, labels
│       │   ├── tools/                   Intent parser, tool definitions, executor
│       │   ├── state-machine/           Readiness, transitions, finalization gate
│       │   └── persistence/             JSON database and localStorage fallback
│       └── memory/                      Entity resolution, relations, events, search
├── scripts/
│   ├── test-memory.ts                   60 memory assertions and 10-step scenario
│   └── test-engine.ts                   46 rule, tool, and gate assertions
├── data/
│   └── kitchenguard-db.json             Seeded demo database
├── stitch-designs/                      Static HTML design references
├── public/
│   └── logo.svg
├── .env.example
├── next.config.mjs
├── tailwind.config.ts
└── package.json
```

## Getting Started

### Prerequisites

- Node.js 18.17 or newer; Node.js 20 LTS is recommended.
- npm.
- An AssemblyAI API key for live speech recognition. The UI still runs without one.

### Install

```bash
git clone https://github.com/BitCrush777/KitchenGuard.git
cd KitchenGuard
npm install
```

### Configure

```bash
cp .env.example .env.local
```

On PowerShell, use `Copy-Item .env.example .env.local`.

Set the key in `.env.local`:

```env
ASSEMBLYAI_API_KEY=your_assemblyai_api_key_here
```

The token route never sends the API key to the browser. It exchanges it for a 600-second streaming token and gives the client a ready-to-use `wss://` URL.

Without the key, `/api/assemblyai/token` returns a `simulation` response with no WebSocket URL. The app stays in its seeded simulation mode, but live microphone transcription does not start.

### Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

### Build and lint

```bash
npm run lint
npx tsc --noEmit
npm run build
npm start
```

The production build completed successfully with Next.js 14.2.35, including linting and type checking.

### Tests

The repository does not define a `test` script. Run the two standalone suites directly:

```bash
npx tsx scripts/test-memory.ts
npx tsx scripts/test-engine.ts
```

The verified result at the time of writing is **106 passing, 0 failing** — 60 memory assertions plus a 10-step end-to-end scenario, and 46 rule, tool, and finalization assertions. `tsx` is fetched through `npx` because it is not listed in `package.json`.

The test scripts write to the same `data/kitchenguard-db.json` used by the app. Run them on a clean checkout, or restore the file afterward if you want the original seed state.

### Deployment

Deploy as a standard Next.js application and set `ASSEMBLYAI_API_KEY` in the host environment. The current storage layer writes to the local filesystem; for durable multi-session use, replace it with a database rather than relying on serverless local storage.

## Media

No screenshots or GIFs are checked into the repository. `public/` contains only `logo.svg`, and `stitch-designs/` contains static HTML design references rather than app screenshots.

Use the live app for a walkthrough:

- [Dashboard](https://kitchenguard01.vercel.app/)
- [Inspection workspace](https://kitchenguard01.vercel.app/inspections/live)
- [Kitchen Memory Registry](https://kitchenguard01.vercel.app/memory)

The deployed build is a seeded demo; see the limitations below before using it to evaluate live voice streaming.

## Status & Limitations

- The live site is reachable, its main pages return 200, and `POST /api/tools/execute` executes rules and returns updated inspection state. However, the deployed build returns **404** for `/api/assemblyai/token` (both GET and POST). Live AssemblyAI streaming therefore cannot start on that deployment; it serves the seeded simulation experience. The streaming code path was not exercised with a real AssemblyAI key during this audit.
- Persistence is a JSON file on the local filesystem, not a database. On Vercel, the filesystem is ephemeral and may be read-only, so writes are not guaranteed to survive a cold start, a new function instance, or concurrent requests. The browser localStorage fallback is per-browser and is not shared across devices.
- The API has no authentication or tenant isolation. Anyone who can reach `/api/tools/execute` can record observations, resolve issues, or finalize an inspection, and the manager override is a request flag rather than an identity check. This is a hackathon prototype, not a deployed compliance system.
- Rule thresholds are prototype defaults, not a certification of HACCP or FDA compliance. Runtime rule edits are not persisted and reset when the server restarts.
- The voice intent parser is deterministic keyword-and-regex matching. It handles the covered inspection and memory phrasings well, but it will not understand arbitrary language the way an LLM would.
- The 106 tests are standalone `tsx` assertions around the stores, parser, rules, tools, and gates. There is no browser end-to-end or microphone test in the repository.
- There is no `LICENSE` file in the repository, so the previous README's MIT claim was unsupported. Add a license before redistributing or reusing the code.

## Author & License

Built by **Sai Darshan K** ([@BitCrush777](https://github.com/BitCrush777)) for the **AssemblyAI Voice Agent Hackathon**.

No license file is included. Add one before redistributing or reusing this code.
