# WorldWalk_IsHeldByEvent

- **Address:** `0x140247D70`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool WorldWalk_IsHeldByEvent(void)`
- **Callers:** WorldMap_TravelOrStartEvent, WorldWalk_RunTask
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether the party may not leave its place by the next road of the walk because the event waiting there was put off.

## Behavior

- V: false unless byte 0x1407831F8 is set and the party's place (0x140D493E8) is the place the event waits at (0x1407831FC).
- V: true when no road is noted (0x140783200 is -1); false when the next road of the walk (the low byte of g_WorldWalkState's list at the current position) is the road the party came by (the low byte of 0x140783200): the way back is open.
- V: at place 2 with event 433, 14 with 218, 0 with 464, and at place 11 with any event, every way is open (false); else true.

## Referenced by

- Observed behaviours: [WorldMapEventPutOff](../behaviors/WorldMapEventPutOff.md)

## Open questions

None recorded.
