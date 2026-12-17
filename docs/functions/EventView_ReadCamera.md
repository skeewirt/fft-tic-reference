# EventView_ReadCamera

- **Address:** `0x14023A7AC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EventView_ReadCamera(void)`
- **Callers:** Battle_EnterEventState, BattleEvent_StartFromVar39, EventScript_SkipTick
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies where the battle camera is into the event view state (event variables 26 to 32), so that an event's camera moves start from there.

## Behavior

- V: variables 29, 30 and 31 get the three angle words of the renderer (+147676, +147678, +147680; a third angle of -1 counts as 0), 32 the scale (+147668), 26 to 28 the point looked at (+147700, +147704 less word_140D408EC << 12, +147708); word_140D408EC is cleared.
- V: EventScript_SkipTick calls it each frame while no event script runs, and then hands the same angles back through Camera_SetAngles; a battle's event takes over from the view the player had.
- V (seen live 2026-12-17): during deployment variable 30 is written here once a frame.

## Referenced by

- Observed behaviours: [BattleCameraGoesThroughTheEventsView](../behaviors/BattleCameraGoesThroughTheEventsView.md)

## Open questions

None recorded.
