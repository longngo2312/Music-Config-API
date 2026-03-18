# Day 2 (Thu) — Backend: Effects CRUD + Widget: First React Hook

## LEARN (1 hour)

### Required Knowledge
- React `useState` — holds data, triggers re-renders when updated
- React `useEffect` — runs side effects (like fetching data) on mount
- `async/await` + `fetch()` — making HTTP requests from the browser
- Custom hooks — reusable functions that start with `use` and call other hooks
- Fallback pattern — try API, keep defaults if it fails (graceful degradation)

### Free Resources (read in this order)
1. **React useState** (15 min):
   https://react.dev/reference/react/useState
   → Read "Usage" section. Focus on: initial value, setter function, re-render trigger.

2. **React useEffect** (20 min):
   https://react.dev/reference/react/useEffect
   → Read "Usage" section. Focus on: "Fetching data with Effects" example. Note the cleanup function.

3. **MDN fetch() API** (10 min):
   https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch
   → Read: "Making a request", "Checking response status", "Reading JSON body"

4. **Study ExportDialog.tsx fetch pattern** (15 min):
   Open `widget.../src/components/ExportDialog.tsx`. Find the fetch() calls.
   Notice: useState for loading/error, useEffect to fetch, try/catch for errors.
   Your hooks will copy this EXACT pattern.

---

## CODE (1 hour)

### Backend (30 min) — File: `Backend-API-Sandbox/server.js`

Add 3 more endpoints:

1. **GET /api/effects** — query all effect_presets, parse params JSON, return array
2. **GET /api/effects/:type** — query by type (e.g., "reverb"), return filtered presets
3. **POST /api/effects** — validate { name, type, params }, INSERT, return 201

Test:
```bash
curl http://localhost:3000/api/effects
curl http://localhost:3000/api/effects/reverb
curl -X POST http://localhost:3000/api/effects \
  -H "Content-Type: application/json" \
  -d '{"name":"big_hall","type":"reverb","params":{"decay":4.0,"mix":0.6}}'
```

Push to Render.

### Widget (30 min) — New Files + PianoRoll

1. **Create `src/hooks/useScales.ts`** — write yourself:
   - `useState<Record<string, number[]>>(SCALES)` — SCALES from constants.ts as initial/fallback
   - `useEffect(() => { fetch /api/scales → transform to Record → setScales }, [])`
   - On error: silently keep fallback (widget never breaks)
   - Return: `{ scales, loading, error }`

2. **Create `src/hooks/useConfig.ts`** — write yourself:
   - `useState` with hardcoded defaults for channels, toneMap, noteFreq, playlistTracks, effectDefaults
   - `useEffect(() => { fetch /api/config → setConfig }, [])`
   - On error: keep defaults
   - Return: `{ channels, toneMap, noteFreq, allNotes, playlistTracks, effectDefaults, loading, error }`

3. **Modify `PianoRoll.tsx`** (3 lines only):
   - Remove `SCALES` from the constants import (line 7)
   - Add: `import { useScales } from '../hooks/useScales'`
   - Inside component: `const { scales } = useScales()`
   - Line 142: `SCALES[scaleName]` → `scales[scaleName]`
   - Line 515: `Object.keys(SCALES)` → `Object.keys(scales)`

### Deliverable
- All 7 backend endpoints on Render
- PianoRoll fetches scales from API with fallback
