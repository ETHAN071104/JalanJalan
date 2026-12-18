# JalanJalan — Collaborative Group Travel Planner

> Turn a group of travellers' individual preferences into one practical, shared itinerary — before the trip and while plans change on the ground.

[Live demo](https://jlnjln.vercel.app) · [Video presentation](https://youtu.be/T0j4UQ7uBC0) · [Slides](https://canva.link/4g8qaylfieh5jw9) · [Getting started](#getting-started) · [How it works](#how-it-works)

![JalanJalan grounded trip itinerary](trip-itinerary-photo-1680x945.png)

## Overview

**JalanJalan** is a collaborative web app for groups planning trips together (built by **Kampung Ren** for CodeNection 2026). Instead of dropping links in a messy group chat until one friend becomes the unpaid planner, everyone joins a private 6-digit room, fills out a quick **Travel DNA** quiz, and votes on real places.

A **deterministic scheduling engine** (not an unchecked AI) turns the group's consensus into a realistic daily itinerary that respects opening hours, pace, meal times, travel distance, accommodation, and arrival/departure times. Once the trip starts, **Live Mode** helps the group adapt to delays, heavy rain, separation, or emergencies without rebuilding the plan from scratch.

## The problem

- **Scattered preferences** — budgets, pace, interests, arrival times, and must-visit spots get lost across chats, spreadsheets, and map pins.
- **Unfair workload & unclear compromises** — one person ends up planning everything, and it is hard to explain why one spot was kept and another dropped.
- **Unrealistic schedules** — manual or raw-AI plans often ignore opening hours, travel time, and transit boundaries.

Existing tools like Wanderlog and TripIt focus on organizing or co-editing a plan *after* decisions are made. JalanJalan focuses on the decision layer between *"everyone has opinions"* and *"the group has a feasible plan."*

## Key features

- **Passwordless private rooms** — 6-digit room codes with anonymous sign-in, realtime member presence, and shared progress.
- **Travel DNA & group summary** — per-person budget, pace, and 5-point interest ratings combined into one shared view once everyone finishes.
- **Consensus place voting** — real places and photos from Google Places with visible consensus tiers and a capacity-aware shortlist.
- **Stay-area recommendation** — suggests a practical area to stay (plus a nearby alternative) based on the geographic spread of selected places, then anchors routes to your exact accommodation.
- **Deterministic daily scheduler** — validates capacity, day clustering, opening hours, meal fit, travel direction, and arrival/departure windows. Unfitted lower-priority stops move to an optional overflow list instead of vanishing silently.
- **Constrained AI editing** — AI-assisted itinerary generation and natural-language edits grounded in real place IDs; invalid plans are rejected before saving.
- **Interactive map & weather** — ordered stops, route lines, travel times, day filters, and weather forecasts attached to each stop.
- **Live Mode** — quick adjustments during the trip for staying longer, running late, losing an item, separation, heavy rain, or emergencies.

## Prototype walkthrough

| Travel DNA | Group Preference Summary |
| --- | --- |
| ![Travel DNA interest questionnaire](docs/images/prototype/travel-dna-interests.png) | ![Group preference summary](docs/images/prototype/group-preference-summary.png) |
| **Place Selection** | **Stay Recommendation** |
| ![Suggested place during selection](docs/images/prototype/place-selection-before.png) | ![Recommended stay area based on selected places](docs/images/prototype/stay-area-recommendation.png) |
| **Travel Boundaries** | **Interactive Map Plan** |
| ![Arrival and departure planning](travel-times-flight-1366x768.png) | ![Interactive map plan](map-plan-correction-1366x768.png) |

| Live Mode |
| --- |
| ![Live trip change controls](live-trip-fix-1478x930.png) |

## How it works

```mermaid
flowchart LR
    U[Travellers] --> N[Next.js / React app on Vercel]
    N <--> S[Supabase Auth, Postgres, RLS & Realtime]
    N --> A[Next.js server routes]
    A --> G[Google Places]
    A --> O[OpenRouter AI]
    A --> R[OpenRouteService]
    A --> W[Open-Meteo Weather]
    A --> P[Deterministic planning & feasibility engine]
    P --> S
    S --> N
```

**Design boundary:** AI proposes within a strict JSON schema, while the deterministic planning engine owns final feasibility (pace, opening hours, geography, route state, and arrival/departure rules) before anything is saved. If OpenRouteService routing is unavailable, the planner falls back cleanly to Haversine distance.

## Getting started

**Prerequisites:**
- Node.js `22.13+`
- A Supabase project with **anonymous sign-ins** enabled
- Supabase CLI (or access to the Supabase SQL editor)
- API keys for the external integrations below

### 1. Clone and install

```bash
git clone https://github.com/ETHAN071104/JalanJalan.git
cd JalanJalan
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env.local` and fill in your keys (never commit `.env.local`):

```dotenv
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=
OPENROUTER_API_KEY=
OPENROUTER_MODEL=
GOOGLE_PLACES_API_KEY=
OPENROUTESERVICE_API_KEY=
```

### 3. Apply database migrations

Run the SQL files in `supabase/migrations/` in filename order, or link your project with the Supabase CLI and run:

```bash
supabase db push
```

*(Optional)* Seed the curated Malaysia place catalogue:

```bash
npm run seed:malaysia-places
```

### 4. Start the dev server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). To test collaboration locally, open two isolated browser sessions, create a trip in the first, and join with the 6-digit code in the second.

### Verification

```bash
npm run typecheck
npx tsx --test tests/*.test.ts
npm run build
```

Last verified: **80 automated domain tests passing** (covering consensus, Travel DNA ranking, capacity, opening hours, meal fit, route direction, stay anchoring, AI persistence gates, fallbacks, and host permissions), plus clean typecheck and production build.

## Tech stack

- **Frontend** — Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Base UI, shadcn components, Lucide icons, dnd-kit
- **Backend & DB** — Next.js route handlers, Supabase Postgres (anonymous auth, Row Level Security, RPC functions, Realtime)
- **AI & external data** — OpenRouter (schema-constrained JSON), Google Places API & Photos, Open-Meteo (weather)
- **Maps & routing** — MapLibre GL (CARTO basemaps), Google Maps 3D (destination preview), OpenRouteService (with Haversine fallback)
- **Hosting** — Vercel + Supabase

## Project structure

```text
JalanJalan/
├── app/                Next.js App Router pages (trip rooms) and API routes
├── components/         UI modules (travel-dna, candidate-places, itinerary, map, live, ui)
├── lib/                Core logic (planner, preferences, routing, weather, live, realtime, supabase)
├── supabase/           Database migrations and configuration
├── scripts/            Helper scripts (e.g. Malaysia place catalogue seeding)
├── tests/              Automated domain test suite
├── docs/               Screenshots and hackathon documentation
└── public/             Static assets, icons, and media
```

## Known limitations

- External APIs require valid keys, quotas, and network access; fallback states cannot replace every provider feature.
- Anonymous auth works well for the prototype, but a larger public launch needs rate limiting and bot protection (e.g. CAPTCHA).
- Flight/hotel booking, payments, expense splitting, and offline mode are out of scope for the current prototype.

## Hackathon process notes

Ideation notes, dropped-feature trade-offs, UI evolution, and the mentor consultation log from CodeNection 2026 are archived in [docs/hackathon-process.md](docs/hackathon-process.md).

## Team & license

Built by **Kampung Ren** — Ethan Lim Yik Hern, Deric Ong Yong Quan, and Tham Kai Le (CodeNection 2026).

No repository-level license file is currently included.
