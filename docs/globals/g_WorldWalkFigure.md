# g_WorldWalkFigure

- **Kind:** global
- **Address:** `0x140D493E0`
- **Area:** [Event system](../areas/event-system.md)
- **Type:** `event system`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

qword: flags of the walking figure (bit 0 position changed, bit 1 heading changed, bit 2 selects the animation set), the high dword is the heading; the figure position is the qword at +0x10 (0x140D493F0)

## Referenced by

- Read by: [WorldWalk_UpdateFigure](../functions/WorldWalk_UpdateFigure.md)
- Written by: [WorldWalk_RunTask](../functions/WorldWalk_RunTask.md), [WorldWalk_UpdateFigure](../functions/WorldWalk_UpdateFigure.md)

## Open questions

None recorded.
