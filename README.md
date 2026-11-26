# BreatheWise AI 2.0

**Submission-ready demo build. Air-quality data is synthetic demo data; AI narration is disabled
(`AI_ENABLED=false`) and every AI surface renders the deterministic fallback. Live-data integration
(R-2) and model-quality validation remain deferred.**

BreatheWise is a clean-air companion for Mumbai households. It shows what the regional air-quality
forecast says, explains it in plain language in English and Hindi, plans a household's day, compares
two journeys across three separate impacts, and answers questions about the air — always with the
source, the limitation and a visible "sample data" label.

This is **not** production software, and it is not a medical or regulatory tool. It makes no
real-time claim, no street-level claim and no health claim.

---

## What it does

| Experience              | Route          | What a reader gets                                                                                                                                                  |
| ----------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Today**               | `/`            | The current PM2.5 concentration with its six-band CPCB reference, freshness, provenance, an 18-hour forecast chart, a household plan and a four-part Daily Briefing |
| **Indoor Air Guardian** | `/indoors`     | A cited indoor action plan in tiers, a purifier-sizing calculator (session-only) and the Indoor Coach explanation card                                              |
| **Journeys**            | `/journeys`    | A comparison of 2–4 travel modes where exposure, emissions and cost stay separate, plus a What-if card after a second, same-distance comparison                     |
| **Community**           | `/community`   | A shared regional brief: 12-hour trend, coverage, a selectable action library and copy/share text that keeps the limitation and attribution                         |
| **Copilot**             | `/copilot`     | A question-and-answer screen over two scopes (`today`, `community`), with evidence chips, refusals that redirect, and a rate-limit notice                           |
| **Settings**            | `/settings`    | The two AI preferences, the AI status, a static example, and household answers                                                                                      |
| **Methodology**         | `/methodology` | Every rule, constant, limitation and the AI data-use fact, with its verification date                                                                               |
| **Onboarding**          | `/onboarding`  | Four household questions, skippable, stored in this browser only                                                                                                    |

The four AI surfaces — Daily Briefing, Copilot, Indoor Coach, What-if — all answer with the
deterministic fallback in this build, clearly labelled "BreatheWise explanation (not AI)".

---

## Architecture

A modular monolith: one Next.js application, strict TypeScript at every boundary, one visual system.

```
app/(app)/…            server pages (Today, Indoors, Journeys, Community, Settings, Methodology, Onboarding)
app/copilot/…          the Copilot screen
app/api/…              9 API routes (air quality, journey, community, health ×2, AI ×4)

src/domain/            pure functions that own every number (bands, forecast anchors, plans,
                       journeys, indoor sizing, briefings, evidence) — no DOM, no I/O
src/contracts/         Zod schemas + hand-written JSON-Schema mirrors for every AI answer
src/services/          server data (fixtures, provider adapters, journey/community/today) and
                       the AI pipeline (context → rate guard → cache → model → schema → guards)
src/prompts/v2/        the five prompt files (system + four workflows), version-pinned
src/features/…         client components, one folder per product surface
src/components/…       the design system (shadcn/ui on Base UI), shell and illustrations
messages/{en,hi}.json  834 keys per locale, no missing translations
data/                  the recorded/synthetic fixtures and the cited action libraries
```

Rules the code enforces, not just documents:

- **Deterministic code owns every number.** A model narrates; it never computes. Every answer is
  checked by a schema, an evidence-id guard, a numeric guard and a unit guard before rendering.
- **No invented value.** A missing value renders `Not available` with its reason. Emissions are
  never numeric (there is no verified factor), and indoor guidance is labelled "guidance, not a
  measurement".
- **Provenance everywhere.** Source, timestamp, resolution, freshness, confidence, `dataKind` and
  `isDemo` travel with every value.
- **Consent is explicit and browser-local.** Two independent preferences; household answers enter
  a request only when both are on. Nothing is persisted from an AI request.
- **One answer, one JSON document.** No streaming anywhere (`OD-3.12`).

---

## Technology stack

| Layer                            | Choice                                                                                      |
| -------------------------------- | ------------------------------------------------------------------------------------------- |
| Framework                        | Next.js (App Router, server components)                                                     |
| Language                         | TypeScript (strict, `exactOptionalPropertyTypes`)                                           |
| UI                               | React, Tailwind CSS v4, shadcn/ui primitives on **Base UI** (not Radix)                     |
| Icons / motion                   | `lucide-react`; CSS motion tokens with a reduced-motion fallback                            |
| Validation                       | Zod at every boundary (requests, fixtures, AI answers)                                      |
| Data                             | Local fixtures only — synthetic demo data, no live provider, no database                    |
| Storage                          | `localStorage` under `bw.v1.*` (consent, household, plan checks) — no accounts              |
| AI (installed, **never called**) | `@google/genai`, behind a server-only client that refuses to build while `AI_ENABLED=false` |
| Tests                            | Vitest (unit + integration), Playwright (five viewport projects), axe-core                  |
| Formatting                       | Prettier, ESLint                                                                            |

Twelve runtime dependencies in total. No charting library, no animation library, no state library.

---

## Install and run

Requires Node.js 20+ and npm.

```bash
npm ci
npx next dev --port 3201      # http://localhost:3201
```

Useful routes: `/` · `/indoors` · `/journeys` · `/community` · `/copilot` · `/settings` ·
`/methodology` · `/onboarding`.

`npm run dev` also works; this project's QA runs on port 3201.

### Environment

No environment variables are required. `AI_ENABLED` is unset, which is the only supported state:
the AI routes answer with the deterministic fallback and construct no client. `.env.example`
documents the variables that would be needed **after** a separate authorisation.

---

## Tests and verification

```bash
npm run verify          # lint → format → types → honesty gate → tests → coverage → build →
                        # bundle scan → synthetic AI evaluation
npm run test            # Vitest (unit + integration)
npm run test:coverage   # with thresholds 85 / 75 / 80 / 85
npx playwright install  # first time only
npm run test:e2e        # Playwright, five viewports (needs the dev server on 3201)
npm run test:e2e:serial # the same suite serially, which is how the phase report ran it

# Individual gates
npm run verify:honesty  # scans rendered JSX, copy and data for untraceable numbers
npm run verify:bundle   # scans .next/static for provider SDKs and key patterns
npm run verify:eval     # 107-case synthetic AI harness (structure, not quality)
```

Current state: **937 unit/integration tests in 62 files**, coverage 95.62 / 88.83 / 95.37 / 97.17,
a production build of 17 routes, and the Playwright suite recorded in
`docs/PHASE_3_10_REPORT.md`. The AI harness prints
`QUALITY GATES: NOT MEASURED (synthetic outputs)` — no model was called.

---

## Synthetic and demo data (important)

- Every air-quality value comes from `data/fixtures/mumbai-synthetic.json`: illustrative values in
  the shape of a CAMS regional forecast, **not** a provider capture and **not** a live reading.
- Screens show a "Sample data" badge, and `/methodology` explains what the sample is.
- The fixture is coarse: one regional grid cell for Mumbai, an indicative CPCB 24-hour reference
  applied to three-hourly points. It is never presented as a ward, street or building measurement.
- There is no database, no account and no analytics. Nothing typed into the household questions
  leaves the browser unless both AI preferences are on — and in this build no request reaches a
  model either way.

---

## Known deferrals

| What                                                            | Status                                                                                                                                                                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **R-2 — live air-quality data (Open-Meteo licensing)**          | **DEFERRED.** Synthetic fixtures only; no live request, no scraping, no real-time claim, and no claim that licensing is resolved. Live data needs a separate post-submission licensing review and explicit authorisation. |
| **R-63 — automatic AI upgrade on visit for the Daily Briefing** | **Unresolved.** The briefing requests once when narration consent is on and a narrator is configured; in this build nothing is configured, so nothing is requested.                                                       |
| **AI answer quality**                                           | **Not measured.** No model has been called; the 12-case Hindi subset is structural only. Every "AI" answer you see is the deterministic fallback.                                                                         |
| **Manual screen-reader (NVDA) pass**                            | **Not performed.** `docs/A11Y_MANUAL_NOTES.md` holds the script and the recording table; it is explicitly unfilled.                                                                                                       |
| **Live-data performance in production**                         | LCP/CLS were measured in a lab on an emulated mid-range device; INP is a field metric and was **not** measured.                                                                                                           |

---

## Documentation

`AGENTS.md` (project contract) · `DESIGN.md` (visual system) · `docs/PROJECT_BRIEF.md` ·
`docs/ARCHITECTURE.md` · `docs/ARCHITECTURE_DECISIONS.md` (ADR-001…ADR-038) · `docs/API.md` ·
`docs/SECURITY.md` · `docs/DATA_SOURCES_AND_LICENSING.md` · `docs/AI_ARCHITECTURE.md` ·
`docs/TESTING.md` · `docs/PHASE_3_10_REPORT.md` (readiness report) · `docs/PROGRESS.md` (session log).

## Licence

**No licence is specified for this repository.** Nothing in it may be treated as MIT, Apache, GPL
or any other licensed grant. The third-party attributions that do apply — Open-Meteo / Copernicus
for the data shape, CPCB and WHO for the reference thresholds, EPA for the indoor guidance — are
recorded in `docs/DATA_SOURCES_AND_LICENSING.md` and shown in the product's attribution blocks.
