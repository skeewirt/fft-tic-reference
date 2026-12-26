# BattleState_ShowGrowth

- **Address:** `0x140205F28`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleState_ShowGrowth(void)`
- **Callers:** sub_1402059AC, sub_140206050, sub_14020D5C4 (2 sites)
- **Callees:** sub_1402607C0, sub_1402387C4, Battle_ShowUnitLevelUp, Battle_ShowJobLevelUp, sub_14030CD08, SceneObject_FindByUnitIndex, sub_1401FF6EC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Battle state 40: the banners after an action for a unit that has grown (level up, job level up) and the message about JP that another unit gets.

## Behavior

- V: sets g_BattleState to 40 and sends message kind 10 for the acting unit (sub_1402387C4).
- V: the dword 0x142FCE7CC picks what is shown: 0 Battle_ShowUnitLevelUp, 1 Battle_ShowJobLevelUp, 2 the unit sub_14030CD08 names (message kind 11 with its number); with no such unit it goes on to the next number.
- V (seen live 2026-12-26): in state 40 the battle waits until the result labels of the action's targets have ended; labels that never run (SceneObjects_DrawAll leaves a unit out whose draw depth is not 1 to 383) keep the battle in this state for good.

## State touched

- Calls: [Battle_ShowUnitLevelUp](Battle_ShowUnitLevelUp.md), [Battle_ShowJobLevelUp](Battle_ShowJobLevelUp.md), [sub_14030CD08](sub_14030CD08.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md)
- Writes: [g_BattleState](../globals/g_BattleState.md)

## Referenced by

- Observed behaviours: [ResultLabelsRunOnlyInsideTheDrawDepthRange](../behaviors/ResultLabelsRunOnlyInsideTheDrawDepthRange.md)

## Notes

Source: exe code read 2026-12-26. 289 bytes, read whole.

## Open questions

? what the word 30 it writes at 0x1408080EC counts.
