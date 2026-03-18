# Day 3 (Fri) — Widget: Wire All Components + End-to-End Test

## LEARN (1 hour)

### Required Knowledge
- How to replace hardcoded imports with dynamic data from hooks
- How to pass hook return values as props to child components
- How graceful degradation works (API down → fallback to defaults)
- How to verify changes end-to-end with curl + browser

### Free Resources (read in this order)
1. **React custom hooks** (20 min):
   https://react.dev/learn/reusing-logic-with-custom-hooks
   → Read: "Extracting your own custom Hook", "Passing reactive values between Hooks"

2. **MDN Response.ok** (10 min):
   https://developer.mozilla.org/en-US/docs/Web/API/Response/ok
   → How to check if a fetch response succeeded and handle errors

3. **Study the 4 files you'll modify today** (30 min):
   Open each file's import section + first 50 lines:
   - `Browser.tsx` — find TONE_MAP (lines 169-192). This is a 23-line block you'll remove.
   - `Mixer.tsx` — find where EFFECT_DEFAULTS is imported and used
   - `useSequencer.ts` — find CHANNELS and DEFAULT_PLAYLIST_TRACKS imports (lines 8, 11)
   - `PianoRoll.tsx` — already wired yesterday, just verify it works

---

## CODE (1 hour)

### Wire remaining 3 component files

1. **`Browser.tsx`** — biggest win (removes 23 lines):
   - Delete the entire TONE_MAP object (lines 169-192)
   - Import useConfig: `import { useConfig } from '../hooks/useConfig'`
   - Inside component: `const { toneMap } = useConfig()`
   - Replace all `TONE_MAP[...]` references with `toneMap[...]`

2. **`Mixer.tsx`** — small swap:
   - Remove `EFFECT_DEFAULTS` from constants import
   - Import useConfig: `import { useConfig } from '../hooks/useConfig'`
   - Inside component: `const { effectDefaults } = useConfig()`
   - Replace `EFFECT_DEFAULTS[...]` with `effectDefaults[...]`

3. **`useSequencer.ts`** — replace init data:
   - Remove `CHANNELS` and `DEFAULT_PLAYLIST_TRACKS` from constants import
   - Import useConfig at hook level (or accept as parameter)
   - Replace `CHANNELS.map(...)` with config channels
   - Replace `DEFAULT_PLAYLIST_TRACKS` with config playlist tracks

### Test end-to-end

```bash
# POST new data via API
curl -X POST https://backend-api-sandbox-aef9.onrender.com/api/scales \
  -H "Content-Type: application/json" \
  -d '{"name":"dorian","intervals":[0,2,3,5,7,9,10]}'

curl -X POST https://backend-api-sandbox-aef9.onrender.com/api/scales \
  -H "Content-Type: application/json" \
  -d '{"name":"harmonic_minor","intervals":[0,2,3,5,7,8,11]}'

curl -X POST https://backend-api-sandbox-aef9.onrender.com/api/effects \
  -H "Content-Type: application/json" \
  -d '{"name":"heavy_reverb","type":"reverb","params":{"decay":5.0,"mix":0.8}}'
```

Then refresh widget → verify:
- PianoRoll dropdown shows "dorian" and "harmonic_minor"
- Mixer can access new effect presets
- Browser tone previews work from API data
- Stop backend → widget still works with hardcoded fallbacks

### Deliverable
- All 5 widget files wired to API
- New scales + effects visible without code changes
- Fallback verified
