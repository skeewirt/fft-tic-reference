# BattleStart_ObjectiveTask

- **Address:** `0x1402CA3AC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleStart_ObjectiveTask(int task, ...)`
- **Callers:** not recorded
- **Callees:** BattleObjective_GetText, ObjectiveBanner_SetText, ObjectiveBanner_ShowText, sub_1401DB4E4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The battle-start task that announces the objective (part read).

## Behavior

- V: sets the objective text in the battle HUD part (the part at +1320 of [[agent + 80] + 64]) with BattleObjective_GetText (the style dropped); plays a sound cue; prepares the event control (sub_1401DB4E4); fills the banner (ObjectiveBanner_SetText); waits 60 frames; then ObjectiveBanner_ShowText.
- V: it builds a row pointer into the table of battle scene window colours (20 bytes per row, rows chosen from word_1408093A4 and a loop counter) at four sites and passes it to SceneWindow_ScaleCornerColours with scale 128; the row's other bytes are not read.

## State touched

- Calls: [BattleObjective_GetText](BattleObjective_GetText.md), [ObjectiveBanner_SetText](ObjectiveBanner_SetText.md), [ObjectiveBanner_ShowText](ObjectiveBanner_ShowText.md)

## Referenced by

- Called by: [EventMode_Dispatch](EventMode_Dispatch.md)
- Observed behaviours: [SceneWindowColourRowsOnlyCornerBytesRead](../behaviors/SceneWindowColourRowsOnlyCornerBytesRead.md)

## Notes

Part read: the sound cue number and the event-control values were not re-checked here. Name is ours.

## Open questions

? the rest of the task.
