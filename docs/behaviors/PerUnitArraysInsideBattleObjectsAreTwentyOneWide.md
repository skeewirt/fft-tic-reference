# PerUnitArraysInsideBattleObjectsAreTwentyOneWide

- **Kind:** observed behaviour
- **Scope:** engine (battle unit slot index)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_Init](../functions/Battle_Init.md), [BattleAct_NoEffectStep](../functions/BattleAct_NoEffectStep.md), [Battle_CommandTask](../functions/Battle_CommandTask.md), [TurnPanel_FillUnitEntry](../functions/TurnPanel_FillUnitEntry.md), [BattleFormation_DrawUnits](../functions/BattleFormation_DrawUnits.md), [Deployment_Start](../functions/Deployment_Start.md), [Deployment_Finish](../functions/Deployment_Finish.md), [EventUnitStatus_SaveAndHide](../functions/EventUnitStatus_SaveAndHide.md), [EventScript_Run](../functions/EventScript_Run.md), [Ai_CollectObstacleUnits](../functions/Ai_CollectObstacleUnits.md), [ProjectilePath_HitTest](../functions/ProjectilePath_HitTest.md), [g_BattleControl](../globals/g_BattleControl.md), [g_GenerateAttackTeamManager](../globals/g_GenerateAttackTeamManager.md), [g_MoveRangeScratch](../globals/g_MoveRangeScratch.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Several battle objects hold a 21-entry array by battle slot among their other fields: the battle controller, the two on-field label screens, the map view camera, the deployment state and the event status store.

## Behavior

- V: the battle controller (g_BattleControl, 0xA95D0 bytes, allocated by Battle_Init): 21 work holders of 136 bytes at +0xA83D8, 21 unit state records of 52 bytes at +0xA8F00, 21 dwords of KO counts at +0xA9494 and 21 bytes at +0xA94E8 (cleared with them by sub_1401E9E10).
- V: code often reaches a work holder as (slot + 0x13CB) x 136 + g_BattleControl (0x13CB x 136 = 0xA83D8), for example at 0x140202D3D and 0x1401FD249, so the array's offset does not appear in those instructions.
- V: the battle HUD screen (66,680 bytes, built in BUi_BattleMenuWindowsCtor): 21 unit tag blocks of 1000 bytes at +0x110, 21 tag entries of 448 bytes at +0x9590 with their previous copy at +0xBA50, and a dword per unit (status icon page) at +0xDF10. The damage label screen holds 21 entries of 144 bytes from +0x30, then a float at +0xC00.
- V: both screens find their widgets by names built as `FieldUnit%02d`.
- M (the two UI layout files): ffto_battle_main_ver04 and ffto_battle_flytext each hold widgets FieldUnit01..FieldUnit21.
- V: BattleFormation_DrawUnits sorts 21 units by depth in two stack arrays of 21 entries of 8 bytes.
- V: the map view camera (0x130 bytes) holds 21 scene object pointers from +0x78 (filled by sub_1401F5FAC).
- V: the deployment state holds 21 entries of 24 bytes from +0x988, written by Deployment_Start and restored by Deployment_Finish.
- V: the event status store starts 0x7F8 bytes into the block g_ListObjectPtr names, which sub_1403166C0 points at the AI's block (g_AiCurrentAction), so the two share memory. Its fields are laid out 21 wide: the saved flags at +924, the status to apply at +945 (EventScript_Run clears both at a script's start), HP words from +966 and a word at +1008.
- V: the obstacle list for shots (Ai_CollectObstacleUnits, in g_MoveRangeScratch): a count, slot bytes at +4, 8-byte points from +0x1C and a dword height per unit from +0xC4; 21 points end where the heights begin.

## Open questions

None recorded.
