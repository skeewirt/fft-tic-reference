# Battle_ApplyCasterResult

- **Address:** `0x14030C1C4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_ApplyCasterResult(int slot)`
- **Callers:** BattleAct_EndStep, Ai_SimulateActionOnTargets
- **Callees:** Mem_CopyChecked, Battle_ApplyActionResult

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the caster's own result of an action (g_CasterResultBlock) to the acting unit: copies it over the unit's result block and runs Battle_ApplyActionResult on it.

## Behavior

- V: sets g_BattleActingUnit = g_PreviewUnitTable + 512 * slot; returns -1 for a slot of 21 or more; stores the slot in byte 1 of xmmword_1407B0760; sets g_BattleActionBlock to the unit's result block (+0x1BE); returns -1 when the unit's +1 byte is 0xFF.
- V: copies 46 bytes of g_CasterResultBlock over the unit's result block (Mem_CopyChecked), then returns Battle_ApplyActionResult(slot); afterwards, when the block's hit byte is 0, its byte +2 is set to 8.
- V: so a status in the block's pending sets (+29 add, +34 remove) reaches the unit through Battle_StatusResolve like any target's, and an HP word reaches its HP.
- V (seen live 2026-12-06): with Poison, Haste, Stone, Doom or Crystal in the block's add set (written there after BattleAct_BuildResult) the caster got the status at the action's end with the game's own tint, icon, countdown and result label; Doom's counter ran out into KO two turns later; Crystal on a unit that was not KO'd made a crystal another unit could step on and use (Restore HP & MP), and on Ramza it ended the battle (Game Over).

## State touched

- Calls: [Mem_CopyChecked](Mem_CopyChecked.md), [Battle_ApplyActionResult](Battle_ApplyActionResult.md)

## Referenced by

- Called by: [BattleAct_EndStep](BattleAct_EndStep.md)
- Observed behaviours: [CrystalStatusMakesACrystalFromAnyUnit](../behaviors/CrystalStatusMakesACrystalFromAnyUnit.md)

## Notes

Name is ours (IDB: sub_14030C1C4).

## Open questions

None recorded.
