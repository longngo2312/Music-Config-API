# Type Cheatsheet — Quick Reference

Use this ONLY to verify your rebuilt types. Try writing them first, then check here.

---

## Core Data Types (constants.ts)

### StepData — a single step in the sequencer grid
- `active: boolean` — is this step on?
- `velocity: number` — how hard (0-1)

### ChannelState — one instrument channel (e.g., "Kick")
- `id: string` — matches CHANNELS array (e.g., 'kick', 'snare')
- `label?: string` — display name override for dynamic channels
- `steps: StepData[]` — array of 16 (or 32) steps
- `muted: boolean`
- `solo: boolean`
- `volume: number` — 0-1
- `pan: number` — -1 (left) to 1 (right)
- `pianoNotes: PianoNote[]` — melodic notes for piano roll
- `stepCount?: 16 | 32` — per-channel step count

### PatternData — a full pattern (contains all channels)
- `name: string`
- `channels: ChannelState[]` — array of 8 channels
- `bpm: number`
- `swing: number`

### PianoNote — a note in the piano roll
- `id: string`
- `pitch: string` — e.g., 'C4', 'F#5'
- `startStep: number`
- `lengthSteps: number`
- `velocity: number`

### PlaylistEntry — a clip on the song timeline
- `id: string`
- `patternIndex: number` — which pattern (-1 for audio clips)
- `bar: number` — start position (0-based)
- `length: number` — length in bars
- `trackIndex: number` — which playlist track row
- `isAudioClip?: true`
- `audioDuration?: number`
- `audioFileName?: string`

### MixerTrack — one mixer channel strip
- `id: number`
- `label: string`
- `volume: number`, `pan: number`
- `muted: boolean`, `solo: boolean`
- `effects: (EffectSlot | null)[]` — 4 effect slots
- `sendAmount: number`
- `channelRouting: number` — maps to channel index (-1 = unrouted)
- `peakLevel: number`

### EffectSlot
- `type: EffectType` — 'reverb' | 'delay' | 'eq' | 'compressor'
- `enabled: boolean`
- `params: Record<string, number>`

---

## Constants
- `NUM_STEPS = 16`
- `DEFAULT_BPM = 120`
- `DEFAULT_VELOCITY = 0.8`
- `MAX_UNDO_STEPS = 20` (note: actual undo stack uses 50 in useSequencer)
- 8 default channels: kick, snare, hihat-c, hihat-o, percussion, bass, synth, fx

---

## Factory Functions
- `createEmptyChannel(id)` → ChannelState with 16 inactive steps, volume 0.8, pan 0
- `createEmptyPattern(name)` → PatternData with 8 empty channels, BPM 120, swing 0
- `createMixerTrack(id, channelRouting?)` → MixerTrack with 4 null effect slots

---

## Music Theory Helpers
- `NOTE_FREQ` — map of note name → frequency (C3-C6, 4 octaves)
- `SCALES` — major, minor, pentatonic, blues, chromatic (semitone offsets from root)
- `isNoteInScale(pitch, root, scale)` — checks if a note belongs to a scale
- `buildNoteFreqMap()` — generates NOTE_FREQ using MIDI formula: `440 * 2^((midi-69)/12)`
