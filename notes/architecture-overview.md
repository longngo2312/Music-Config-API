# Architecture Overview — Producer Loop Lab

Use this as your reference while rebuilding. Do NOT copy-paste — read, close, then write from understanding.

---

## Layer Cake (top to bottom)

```
UI Components (ChannelRack, PianoRoll, Mixer, PlaylistView, TransportBar)
       |
       v
   HomePage.tsx — calls useSequencer(), passes ~70 functions down as props
       |
       v
   useSequencer.ts — central orchestrator (state management, CRUD, optimistic updates)
       |
       v
   useAudioEngine.ts — Web Audio API (synthesis, scheduling, effects, offline render)
       |
       v
   RecordRoom (useQuery / useMutations) — real-time synced persistent storage
       |
       v
   schemas.ts — 5 collections with RBAC permissions
       |
       v
   constants.ts — all TypeScript types, interfaces, factory functions, music theory
```

---

## The 5 Collections

| Collection | Purpose | Write Frequency | Who Writes |
|---|---|---|---|
| `users` | User profiles | Rare | SDK auto-manages |
| `patterns` | Channel steps, piano notes, BPM | Very frequent (every step toggle) | Members |
| `daw-projects` | Playlist, mixer state | Moderate (debounced 500ms) | Members (own) |
| `daw-sessions` | Presence tracking | Every 30s heartbeat | Everyone (own) |
| `shared-bookmarks` | Cross-room links | Rare | Everyone (own) |

---

## Why Patterns + Projects Are Separate

1. **Write frequency** — patterns change on every step toggle (high frequency), projects change when playlist/mixer changes (moderate). Merging them = unnecessary writes.
2. **Permission granularity** — patterns: all members can write all. Projects: members write own only. Different RBAC needs.
3. **Collaboration conflicts** — two users editing different patterns simultaneously won't conflict. If merged, concurrent writes to one big object = merge hell.

---

## The Optimistic Update Pattern

```
User action (e.g., toggleStep)
    |
    v
1. pendingChannelsRef.current = newChannels    // synchronous ref (for next rapid call)
2. channelsRef.current = newChannels           // audio engine reads this ref
3. setOptimisticChannels(newChannels)          // triggers React re-render
4. patPut(recordId, updatedPattern)            // async write to RecordRoom
    |
    v
5. RecordRoom confirms → useQuery re-fires → optimisticChannels cleared on next pattern switch
```

**Why this 3-layer approach?**
- `pendingChannelsRef` — handles rapid successive calls (user clicking fast)
- `channelsRef` — audio engine reads during playback (no stale closures)
- `setOptimisticChannels` — React state for UI re-render

---

## Why Refs for Audio

The scheduler runs via `setInterval` (25ms tick). If it read React state, it would capture stale values from the closure when the interval was created. Refs always point to current value.

```
BAD:  setInterval(() => { console.log(bpm) }, 25)     // bpm is stale!
GOOD: setInterval(() => { console.log(bpmRef.current) }, 25)  // always current
```

Same applies to: `channelsRef`, `swingRef`, `totalStepsRef`, `viewModeRef`

---

## Audio Scheduling: Lookahead Pattern

```
Scheduler tick (every 25ms via setInterval)
    |
    v
Calculate: which steps fall between NOW and NOW + 100ms (lookahead)?
    |
    v
For each step in that window:
    Schedule note at exact Web Audio time (ctx.currentTime + offset)
    |
    v
Web Audio plays note at precise time (hardware-level accuracy)
```

**Why not just setInterval to play notes?**
- JavaScript timers are imprecise (can be 5-50ms late)
- Web Audio `ctx.currentTime` is hardware-clock precise
- Lookahead = schedule ahead so the audio thread has notes queued before they need to play

---

## Dual Entry Points

```
App.tsx
  |
  ├─ isWidgetContext()? → WidgetApp (iframe on DeepSpace canvas)
  |                        - uses postMessage for auth token
  |                        - getWidgetRoomId() from URL params
  |
  └─ else → DeployedApp (standalone at a URL)
              - uses DeepSpacePill for auth
              - same RecordProvider setup
```

Both wrap the app in:
```
RoomContext.Provider → RecordProvider (keyed by activeRoomId) → ToastProvider → AppRouter
```

Key insight: `RecordProvider key={activeRoomId}` — changing rooms remounts ALL data hooks, giving you a fresh data context.

---

## Component Hierarchy

```
HomePage
  ├── TransportBar (play/stop/BPM/swing/metronome/song-mode)
  ├── PatternManager (pattern tabs: select/add/clone/delete)
  ├── SplitHandle (draggable divider)
  ├── [Top Panel - switches by viewMode]
  |   ├── ChannelRack (step sequencer grid — 8 channels x 16 steps)
  |   ├── PianoRoll (melodic note editor — most complex component)
  |   └── Mixer (multi-track faders + effects)
  ├── [Bottom Panel - switches by tab]
  |   ├── PlaylistView (song arrangement timeline)
  |   └── Browser (file import via File System Access API)
  └── FloatingPanel (spectrum analyzer, tutorial, chord suggester)
```
