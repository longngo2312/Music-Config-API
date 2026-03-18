# Producer Loop Lab — Rebuild Gameplan

**Goal:** Understand entire codebase, rebuild core features from scratch, prep for Friday demo.

---

## Day 1 (Tue) — Foundation: Data Model + Architecture
**Directory:** `day1-foundation/`

### Tasks
1. **Explain:** Why are `patterns` and `daw-projects` separate collections?
2. **Rebuild from memory:** Write `StepData`, `ChannelState`, `PatternData` interfaces
3. **Rebuild from memory:** Write `createEmptyChannel()` and `createEmptyPattern()` factories
4. **Rebuild:** Minimal `schemas.ts` — define `patterns` collection with RBAC permissions
5. **Sketch:** Data flow diagram (user tap → optimistic update → RecordRoom → other users)

### Deliverable
- `my-constants.ts` — your hand-written type definitions + factories
- `my-schemas.ts` — your hand-written collection schemas
- `data-flow-diagram.md` — the 5-stop data flow from tap to sync
- Slack update template in `notes/day1-recap.md`

---

## Day 2 (Wed) — Engine: Hooks + Audio
**Directory:** `day2-engine/`

### Tasks
1. **Explain:** Why refs instead of state for audio engine? (stale closures)
2. **Explain:** What is the optimistic update pattern? (pendingChannelsRef → setOptimisticChannels → patPut)
3. **Rebuild:** `toggleStep()` function from scratch
4. **Rebuild:** Minimal `updateCurrentPattern()` with optimistic update
5. **Explain:** Lookahead scheduling (25ms tick, 100ms lookahead) — why not setInterval?
6. **Rebuild:** Basic scheduler tick function skeleton

### Deliverable
- `my-toggle-step.ts` — your hand-written toggleStep
- `my-update-pattern.ts` — your optimistic update function
- `my-scheduler.ts` — scheduler tick skeleton
- Slack update template in `notes/day2-recap.md`

---

## Day 3 (Thu) — UI Layer + Bug Fix
**Directory:** `day3-ui/`

### Tasks
1. **Explain:** How does useSequencer return ~70 functions to HomePage?
2. **Explain:** ChannelRack grid rendering — how steps map to visual grid
3. **Find & fix:** Step toggle sound glitch (or another bug)
4. **Trace:** Full path from "user clicks step" through ChannelRack → useSequencer → useAudioEngine → sound

### Deliverable
- `my-channel-rack-logic.md` — written explanation of grid rendering approach
- Bug fix PR or description
- Slack update in `notes/day3-recap.md`

---

## Day 4 (Fri) — Polish + Demo
**Directory:** `day4-polish/`

### Tasks
1. WAV export: understand `renderOffline()` flow
2. Record 1-min Loom demo
3. Write Slack message with metrics

### Deliverable
- Loom link
- Slack message with metrics (e.g., "2x faster UI via optimistic updates", "5 collections, 8 channels, 16-step sequencer")

---

## Key Metrics for Demo
- 5 RecordRoom collections with RBAC
- Optimistic updates: instant UI, async persistence
- Web Audio lookahead scheduling: glitch-free playback
- 8 synthesized drum channels (no sample files needed)
- Real-time collaboration via useQuery subscriptions
- Undo/redo (50-entry stack)
- Song mode with playlist arrangement
- Per-channel effects chain (reverb, delay, EQ, compressor)
