# Producer Loop Lab — Music Config API Gameplan

**Goal:** Extract 78 lines of hardcoded config from the widget into a backend Music Config API (7 endpoints, 3 tables). Ship demo by Saturday.

**Format:** Each day = 1 hour LEARN + 1 hour CODE. Read first, build second.

---

## Day 1 (Wed) — Backend: SQLite Tables + Config Endpoint + Scales CRUD

### Required Knowledge
- How Express.js handles routes and middleware
- How SQLite stores and queries data
- What REST API conventions mean (GET = read, POST = create, status codes)
- How JSON.parse/JSON.stringify work for storing arrays in SQLite

### Learn (1 hour) — Read These Free Resources
1. **Express.js Crash Course (read, don't watch):**
   https://expressjs.com/en/starter/hello-world.html
   → Read: Hello World, Basic Routing, Static Files (15 min)

2. **SQLite + better-sqlite3 basics:**
   https://github.com/WiseLibs/better-sqlite3/blob/master/docs/api.md
   → Read: `.prepare()`, `.run()`, `.get()`, `.all()` sections only (15 min)

3. **REST API design in 5 minutes:**
   https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Server-side/Express_Nodejs/routes
   → Read: Route parameters, HTTP methods, status codes (15 min)

4. **Study the existing server.js pattern:**
   Open `Backend-API-Sandbox/server.js` — read all 93 lines. Notice how `projects` endpoints work. Your new endpoints follow the EXACT same pattern. (15 min)

### Code (1 hour) — Build These

| Task | File | What You Write |
|---|---|---|
| Add `scales` table + seed 5 scales | `server.js` (after line 25) | CREATE TABLE + 5x INSERT OR IGNORE |
| Add `config` table + seed channels, toneMap, noteFreq, playlistTracks | `server.js` | CREATE TABLE + 4x INSERT OR IGNORE with JSON.stringify |
| Add `effect_presets` table + seed 4 defaults | `server.js` | CREATE TABLE + 4x INSERT OR IGNORE |
| Add `GET /api/config` endpoint | `server.js` | Query config table, parse JSON values, return combined object |
| Add `GET /api/scales` endpoint | `server.js` | Query scales table, parse intervals, return array |
| Add `GET /api/scales/:name` endpoint | `server.js` | Query by name, return 404 if missing |
| Add `POST /api/scales` endpoint | `server.js` | Validate body, INSERT, return 201 |
| Test all 4 endpoints with curl | Terminal | curl localhost:3000/api/config, /api/scales, POST scale |

### Deliverable
- 4 working endpoints on localhost
- Git commit + push → Render deploys automatically

### Slack Update Template
> Day 1: Added `config`, `scales`, `effect_presets` tables to Backend-API-Sandbox. 4 endpoints working (GET /api/config, GET/POST /api/scales). Seeded all existing hardcoded data. Deployed to Render.

---

## Day 2 (Thu) — Backend: Effects CRUD + Widget: First Hook

### Required Knowledge
- How React `useState` holds data that triggers re-renders
- How React `useEffect` runs code on component mount (like fetching data)
- How `async/await` + `fetch()` work together
- What a "custom hook" is (just a function starting with `use` that calls other hooks)
- What a "fallback" pattern is (try API, keep defaults if it fails)

### Learn (1 hour) — Read These Free Resources
1. **React useState — official docs:**
   https://react.dev/reference/react/useState
   → Read: "Usage" section, especially "Updating state based on the previous state" (15 min)

2. **React useEffect — official docs:**
   https://react.dev/reference/react/useEffect
   → Read: "Usage" section, focus on "Fetching data with Effects" example (20 min)

3. **fetch() API basics:**
   https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
   → Read: "Making a request", "Checking response", "Reading JSON" sections (10 min)

4. **Study the existing ExportDialog.tsx fetch pattern:**
   Open `widget.../src/components/ExportDialog.tsx` — find the `fetch()` calls. This is the exact pattern you'll copy for your hooks. (15 min)

### Code (1 hour) — Build These

| Task | File | What You Write |
|---|---|---|
| Add `GET /api/effects` endpoint | `server.js` | Query effect_presets table, return array |
| Add `GET /api/effects/:type` endpoint | `server.js` | Query by type, return filtered list |
| Add `POST /api/effects` endpoint | `server.js` | Validate { name, type, params }, INSERT, return 201 |
| Push backend + test with curl | Terminal | Test all 7 endpoints |
| Create `useScales.ts` hook | `src/hooks/useScales.ts` | useState(SCALES) + useEffect fetch + fallback |
| Create `useConfig.ts` hook | `src/hooks/useConfig.ts` | useState(defaults) + useEffect fetch /api/config + fallback |
| Wire PianoRoll.tsx | `src/components/PianoRoll.tsx` | Replace SCALES import → useScales() call (3 lines) |

### Deliverable
- All 7 backend endpoints working on Render
- PianoRoll loads scales from API
- Fallback works if API is down

### Slack Update Template
> Day 2: All 7 Music Config API endpoints live. Created useScales + useConfig React hooks. PianoRoll now fetches scales from backend with hardcoded fallback. Learned useState, useEffect, async fetch pattern.

---

## Day 3 (Fri) — Widget: Wire All Components + End-to-End Test

### Required Knowledge
- How to pass hook data as props to child components
- How to replace hardcoded imports with dynamic data
- How to test graceful degradation (API down → fallback works)
- How to use curl to POST new data and verify it appears in the UI

### Learn (1 hour) — Read These Free Resources
1. **React custom hooks pattern:**
   https://react.dev/learn/reusing-logic-with-custom-hooks
   → Read: "Extracting your own custom Hook" and "Passing reactive values between Hooks" (20 min)

2. **Error handling in fetch:**
   https://developer.mozilla.org/en-US/docs/Web/API/Response/ok
   → Read: how to check `response.ok` and handle errors gracefully (10 min)

3. **Study the 4 widget files you'll modify:**
   Open and read the import sections + first 30 lines of each:
   - `Browser.tsx` — find TONE_MAP (lines 169-192)
   - `Mixer.tsx` — find EFFECT_DEFAULTS usage
   - `useSequencer.ts` — find CHANNELS and DEFAULT_PLAYLIST_TRACKS imports
   - `PianoRoll.tsx` — already wired yesterday, review it works (30 min)

### Code (1 hour) — Build These

| Task | File | What You Write |
|---|---|---|
| Wire Browser.tsx — replace TONE_MAP | `src/components/Browser.tsx` | Remove 23-line TONE_MAP block, use useConfig().toneMap |
| Wire Mixer.tsx — replace EFFECT_DEFAULTS | `src/components/Mixer.tsx` | Swap EFFECT_DEFAULTS import → useConfig().effectDefaults |
| Wire useSequencer.ts — replace CHANNELS + PLAYLIST_TRACKS | `src/hooks/useSequencer.ts` | Swap hardcoded imports → useConfig() data |
| POST new scales via curl | Terminal | Add dorian, harmonic_minor, mixolydian |
| POST new effect preset via curl | Terminal | Add "heavy_reverb" with high decay/mix |
| End-to-end test | Browser | Verify all components load API data |
| Fallback test | Browser | Stop backend, confirm widget still works |

### Deliverable
- All 5 widget files updated
- New scales + effects visible in UI without code changes
- Fallback verified

### Slack Update Template
> Day 3: Wired all 5 widget components to Music Config API. Removed 78 lines of hardcoded data. Added dorian scale + heavy reverb preset via API — appeared in UI instantly. Fallback tested: widget works offline. Zero breaking changes.

---

## Day 4 (Sat) — Demo Recording + Ship

### Required Knowledge
- How to record a clear, concise screen recording
- How to write metrics that impress a technical founder
- How to explain the "why" behind architectural decisions

### Learn (1 hour) — Prep These
1. **Practice your demo script out loud 3 times** (20 min)
2. **Review grill questions** — open `notes/grill-questions.md`, answer questions 1-10 out loud (20 min)
3. **Write your Slack message draft** (10 min)
4. **Re-read `notes/architecture-overview.md`** to refresh the big picture (10 min)

### Code (1 hour) — Ship These

| Task | File | What You Write |
|---|---|---|
| Record 2-min Loom demo | Loom | See script below |
| Write final Slack message | Slack | See template below |
| Optional stretch: Add "Add Scale" button in PianoRoll | `PianoRoll.tsx` | Text input + POST fetch on submit |

### Loom Demo Script (2 min)
1. **(0-15s)** "I built a Music Config API for Producer Loop Lab"
2. **(15-40s)** Show server.js: "3 tables, 7 REST endpoints, Express + SQLite"
3. **(40-60s)** Terminal: curl POST a new scale → show 201 response
4. **(60-80s)** Refresh widget → new scale appears in PianoRoll dropdown
5. **(80-100s)** Show useConfig hook code: "useState for defaults, useEffect to fetch, fallback if API fails"
6. **(100-115s)** Show Browser.tsx diff: "23 lines of hardcoded data → 1 hook call"
7. **(115-120s)** "Config is now API-driven. No frontend deploys needed to add scales, effects, or instruments."

### Final Slack Message Template
> **Music Config API — Producer Loop Lab v1.1**
>
> Built a backend Music Config API that serves all widget configuration:
> - **7 REST endpoints** (config, scales CRUD, effects CRUD)
> - **78 lines** of hardcoded data extracted from widget to backend
> - **3 SQLite tables** (config, scales, effect_presets)
> - **Zero breaking changes** — hardcoded fallbacks preserved
> - Add new scales, effects, drum kits via POST without touching frontend
>
> **Learned:** React useState/useEffect, custom hooks, async fetch, error handling, REST CRUD, SQLite, Express routing, graceful degradation
>
> Demo: [Loom link]

---

## Key Metrics for Demo
- 7 new REST endpoints
- 78 lines of hardcoded config → API-driven
- 3 SQLite tables with seed data
- 2 custom React hooks (useConfig, useScales)
- 5 widget files cleaned up
- Full fallback: widget works even if backend is down
- Extensible: POST new musical data without deploying code
