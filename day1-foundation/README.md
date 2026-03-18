# Day 1 — Foundation Rebuild

## Instructions

Create these files BY HAND (no copy-paste from original):

### 1. `my-constants.ts`
Write from memory:
- `StepData` interface
- `ChannelState` interface
- `PatternData` interface
- `PianoNote` interface
- `CHANNELS` array (8 default channels with id, name, color)
- `createEmptyChannel(id)` factory
- `createEmptyPattern(name)` factory
- `NUM_STEPS`, `DEFAULT_BPM`, `DEFAULT_VELOCITY` constants

### 2. `my-schemas.ts`
Write from memory:
- `patterns` collection schema with fields and RBAC permissions
- `daw-projects` collection schema
- `daw-sessions` collection schema
- Think about WHY each permission is set the way it is

### 3. `data-flow-diagram.md`
Fill in the 5 stops:
```
User taps step → [1] → [2] → [3] → [4] → [5] Other user sees it
```

## After you're done
- Diff your files against the originals
- Note what you got wrong — those are your weak spots
- Write your Day 1 recap in `../notes/day1-recap.md`
