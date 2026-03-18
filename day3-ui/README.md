# Day 3 — UI Layer + Bug Fix

## Instructions

### 1. `my-channel-rack-logic.md`
Write an explanation of how ChannelRack renders the step grid:
- How are 8 channels x 16 steps mapped to the visual grid?
- What happens on step click? Trace the full path.
- How does the current-step highlight work during playback?

### 2. Bug Hunt
Find and fix at least 1 bug. Candidates:
- Step toggle sound glitch (does the preview sound play at wrong velocity?)
- Any stale closure issues in callbacks
- Missing memoization causing unnecessary re-renders

### 3. Full Trace
Document the complete path for "user clicks step 5 on kick channel":
```
ChannelRack onClick → ??? → sound plays + grid updates + storage syncs
```

## Key concepts
- How does HomePage destructure useSequencer's return value?
- Why are most callbacks wrapped in useCallback?
- What props does ChannelRack receive?
