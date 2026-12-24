# WorldMapEventPutOff

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [WorldWalk_IsHeldByEvent](../functions/WorldWalk_IsHeldByEvent.md), [SortieConfirm_Open](../functions/SortieConfirm_Open.md), [WorldWalk_RunTask](../functions/WorldWalk_RunTask.md), [WorldMap_TravelOrStartEvent](../functions/WorldMap_TravelOrStartEvent.md), [WorldMap_InitLocations](../functions/WorldMap_InitLocations.md), [SaveWork_PackFromLive](../functions/SaveWork_PackFromLive.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the world map remembers of a story event the player has put off (Cancel in the window before a battle): where it waits and by which road the party came, so that only the way back is open.

## Behavior

- V: byte 0x1407831F8 says there is one; dword 0x1407831FC is the place it waits at, 0x140783200 the road the party came by (a word of the walk's list, -1: none).
- V: dwords 0x140783208 and 0x14078320C are the place and the road of the last stretch walked (WorldWalk_RunTask); they are copied to the first two when an event is found there.
- V: dword 0x140783204 is the place the walk was to go on to: SortieConfirm_Open reads it from the record of the walk's last road (byte +1 when it is walked backwards, else +2), and WorldMap_ScreenInput goes on there once, then writes -1.
- V: the save holds all of them (SaveWork_PackFromLive); WorldMap_InitLocations drops them when the party stands elsewhere.
- V: the walk's list (0x140D8DBC8) has up to 16 words: the road's number in the low byte, bit 0x100 for a road walked from its second place to its first. Every reader takes the road by that byte.

## Open questions

None recorded.
