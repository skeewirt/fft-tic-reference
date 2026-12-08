# EventViewerReplayBattle

- **Kind:** observed behaviour
- **Scope:** event viewer replays of story events set on a battle map
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventViewer_StartReplay](../functions/EventViewer_StartReplay.md), [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md), [ScenePreview_IndexOfSlot](../functions/ScenePreview_IndexOfSlot.md), [Battle_StatusResolve](../functions/Battle_StatusResolve.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A replay from the event viewer of a story event that plays on a battle map builds the battle scene: the battle controller exists and the battle unit table holds the scene's units, so code that reads battle units works during the replay as in the story.

## Behavior

- V (seen live 2026-12-08, Marquis Elmdore's Rescue, event 43): during the replay g_BattleControl was set; script reference 32 resolved (EventRef_ResolveSlot, then ScenePreview_IndexOfSlot) to battle record 1, which held Wiegraf (job 32, HP 73) with the scene's other units in records 0..7.
- V (same replay): Battle_StatusResolve(1, 1) with Poison in the record's pending add set set the status in its effective set (+0x61 byte 3 = 0x80), and a store to its HP word held for the rest of the scene.
- V (seen live 2026-12-08): g_BattleControl read 0 on the world map before the replay and again on the Events page after it ended.
- ?: whether replays of events off the battle maps (towns, the world map) leave the battle controller unset was not checked.

## Notes

Our names. Tags: V seen live in a replay.

## Open questions

None recorded.
