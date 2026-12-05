# g_WorldWalkState

- **Kind:** global
- **Address:** `0x140D8DBB0`
- **Area:** [Event system](../areas/event-system.md)
- **Type:** `event system`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

block: the state of the world-map walk along roads (flag dword: bit 0 active, bit 1 reversed; road index +4, segment index +8, segment count +12, step counter +16, stretch length +20, locations +104 / +108, heading +112, start +128, end +136)

## Referenced by

- Read by: [WorldWalk_RunTask](../functions/WorldWalk_RunTask.md)
- Written by: [WorldWalk_StartSegment](../functions/WorldWalk_StartSegment.md)

## Open questions

None recorded.
