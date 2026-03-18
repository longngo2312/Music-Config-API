# Day 4 (Sat) — Demo Recording + Ship

## LEARN (1 hour) — Prep

### Required Knowledge
- How to explain architectural decisions concisely ("why backend, not just frontend?")
- How to present metrics that impress a technical founder
- How to handle grill questions about your code

### Prep Tasks
1. **Practice demo script out loud 3 times** (20 min)
   Record yourself on your phone first. Watch it. Fix awkward parts.

2. **Grill question practice** (20 min)
   Open `notes/grill-questions.md`. Answer questions 1-10 out loud in <30 seconds each.
   Key ones to nail:
   - "Why extract config to a backend instead of keeping it hardcoded?"
   - "What happens if the API is down?"
   - "How does useState trigger a re-render?"
   - "Why useEffect and not just calling fetch at the top of the component?"

3. **Draft your Slack message** (10 min)

4. **Re-read `notes/architecture-overview.md`** (10 min)

---

## CODE (1 hour) — Ship

### Record 2-min Loom Demo

**Script:**
1. **(0-15s)** "I built a Music Config API for Producer Loop Lab"
2. **(15-40s)** Show server.js in VS Code: "3 SQLite tables, 7 REST endpoints, Express backend"
3. **(40-60s)** Terminal: curl POST a new scale called "lydian" → show 201 response
4. **(60-80s)** Refresh widget → "lydian" appears in PianoRoll scale dropdown
5. **(80-100s)** Show useConfig hook: "useState initializes with hardcoded defaults, useEffect fetches from API on mount, catch block keeps fallback if API fails"
6. **(100-115s)** Show Browser.tsx git diff: "23 lines of hardcoded TONE_MAP → replaced with 2-line hook call"
7. **(115-120s)** "The widget's config is now fully API-driven. New scales, effects, and instruments can be added without touching frontend code."

### Final Slack Message

> **Music Config API — Producer Loop Lab v1.1**
>
> Built a backend Music Config API that serves all widget configuration:
> - **7 REST endpoints** (GET /api/config, scales CRUD, effects CRUD)
> - **78 lines** of hardcoded data extracted from widget to backend
> - **3 SQLite tables** seeded with all existing data
> - **2 custom React hooks** (useConfig, useScales) with graceful fallback
> - **Zero breaking changes** — widget works even if backend is down
> - Add new scales, effects, or drum kits via `curl POST` without deploying
>
> **What I learned:** React useState/useEffect, custom hooks, async fetch,
> error handling, REST CRUD, SQLite, Express routing, graceful degradation
>
> Demo: [Loom link]

### Optional Stretch
If you have time left, add an "Add Scale" button directly in PianoRoll:
- Text input for scale name
- Text input for intervals (comma-separated numbers)
- Submit button that POSTs to `/api/scales`
- On success: refetch scales so dropdown updates immediately
