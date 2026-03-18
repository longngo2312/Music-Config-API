# Day 4 — Polish + Demo

## WAV Export
Understand the `renderOffline()` flow in useAudioEngine:
- Creates an `OfflineAudioContext`
- Renders all patterns/playlist into a buffer
- Encodes as WAV and triggers download

## Loom Demo Script (1 min)
1. (0-10s) "This is Producer Loop Lab — a collaborative DAW built on DeepSpace"
2. (10-25s) Show step sequencer: toggle some steps, hear playback
3. (25-35s) Show collaboration: "Data syncs in real-time via RecordRoom"
4. (35-45s) Show piano roll or mixer briefly
5. (45-55s) "Key technical wins: optimistic updates for instant UI, Web Audio lookahead for glitch-free playback, 5 RecordRoom collections with RBAC"
6. (55-60s) "Built as a DeepSpace widget — runs in iframe on canvas"

## Slack Metrics Template
```
Producer Loop Lab v1.1 shipped:
- 5 RecordRoom collections with role-based access
- Optimistic updates: instant UI response, async persistence
- Web Audio lookahead scheduling: zero-glitch playback
- 8 synthesized channels (no sample files needed)
- Real-time multi-user collaboration
- Undo/redo (50-entry stack)
- Song mode with playlist arrangement
- Per-channel effects: reverb, delay, EQ, compressor
```
