# Grill Questions — Practice These

Senior dev will ask these. Practice answering out loud in 30 seconds or less.

---

## Architecture
1. Why are patterns and projects separate collections instead of one big state object?
2. Walk me through what happens when User A toggles a step and User B sees it update.
3. Why does RecordProvider use `key={activeRoomId}`? What happens when the key changes?
4. What's the difference between WidgetApp and DeployedApp? Why do you need both?

## Optimistic Updates
5. What problem does the optimistic update pattern solve?
6. Why do you need BOTH `pendingChannelsRef` AND `setOptimisticChannels`? Why not just one?
7. What happens if the patPut() call fails after the optimistic update? (Think about this — it's a gap)

## Audio Engine
8. Why refs instead of React state for the audio engine?
9. Explain the lookahead scheduling pattern. Why 25ms tick + 100ms lookahead?
10. What would happen if you used setInterval directly to play sounds instead of lookahead?
11. How does swing work in the scheduler? (hint: even steps shift forward in time)

## Storage / RBAC
12. What's the difference between `read: true`, `read: 'own'`, and `read: false`?
13. Why can viewers create `daw-sessions` but not `patterns`?
14. What happens if a viewer tries to write to patterns? Where is that enforced?

## Performance
15. Why is project persistence debounced at 500ms?
16. What would happen without debouncing? (hint: patPut on every step toggle)
17. How does the undo stack work? Why cap at 50 entries?

## Song Mode
18. How does the playlist resolve pattern clips to actual steps during playback?
19. What's the relationship between PlaylistEntry.patternIndex and the patterns array?

## UI
20. How does HomePage distribute useSequencer's ~70 return values to child components?
21. Why is PianoRoll the most complex component? What interactions does it handle?
