# g_BattleState

- **Kind:** global
- **Address:** `0x140C6B1CC`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `int`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle state word the battle state machine switches on. State 3 runs the command confirm dispatch; other values drive the other steps.

## Behavior

- V: C4 records state 3 as the confirm state of sub_140210AF0.
- V: seen live (2026-12-21): 4 while an own unit's command menu waits, 13 while a move tile is chosen, 17 while a unit walks, 19 while the facing prompt is up.

## Referenced by

- Observed behaviours: [BattleFacingPromptPreview](../behaviors/BattleFacingPromptPreview.md), [TurnStartWaitsForTheUnitSprite](../behaviors/TurnStartWaitsForTheUnitSprite.md)
- Read by: [BattleTurn_EventCheck](../functions/BattleTurn_EventCheck.md), [Battle_TimelineFocusCamera](../functions/Battle_TimelineFocusCamera.md), [Battle_UnitStatusFillAlt](../functions/Battle_UnitStatusFillAlt.md), [Game_MainLoop](../functions/Game_MainLoop.md), [TurnPanel_RefreshUnit](../functions/TurnPanel_RefreshUnit.md), [sub_140206CE8](../functions/sub_140206CE8.md), [sub_140210AF0](../functions/sub_140210AF0.md)
- Written by: [BattleState_ShowGrowth](../functions/BattleState_ShowGrowth.md), [Battle_EnterEventState](../functions/Battle_EnterEventState.md), [Game_MainLoop](../functions/Game_MainLoop.md), [TitleScene_Start](../functions/TitleScene_Start.md)

## Open questions

None recorded.
