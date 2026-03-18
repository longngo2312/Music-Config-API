# Day 2 — Engine Rebuild

## Instructions

### 1. `my-toggle-step.ts`
Write the `toggleStep(channelIndex, stepIndex)` function:
- Must read from `pendingChannelsRef` (why?)
- Must do optimistic update (3 writes: ref, ref, setState)
- Must trigger sound preview when placing a step
- Must call `patPut()` for persistence

### 2. `my-update-pattern.ts`
Write `updateCurrentPattern(updater)`:
- Takes an updater function `(pattern) => pattern`
- Uses refs to avoid stale closures (which refs?)
- Applies optimistic update before storage write

### 3. `my-scheduler.ts`
Write the scheduler tick function skeleton:
- What is `nextStepTime`? How does it advance?
- How do you calculate step duration from BPM? (`60 / bpm / 4`)
- Where does swing apply? (even-numbered steps)
- How do you schedule a note at a precise Web Audio time?

## Key concepts to explain (write answers in the file)
- Why `useRef` instead of `useState` for `channelsRef`, `bpmRef`?
- What is a "stale closure" and when does it happen?
- Why 25ms tick interval specifically? Why not 10ms or 100ms?
