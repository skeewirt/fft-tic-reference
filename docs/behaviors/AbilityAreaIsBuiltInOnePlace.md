# AbilityAreaIsBuiltInOnePlace

- **Kind:** observed behaviour
- **Scope:** engine (ability areas)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleRange_MarkArea](../functions/BattleRange_MarkArea.md), [BattleRange_ApplyShape](../functions/BattleRange_ApplyShape.md), [BattleAction_GetRangeInfo](../functions/BattleAction_GetRangeInfo.md), [TileOverlay_Update](../functions/TileOverlay_Update.md), [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md), [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md), [BattleRange_SpreadDiamond](../functions/BattleRange_SpreadDiamond.md), [BattleRange_KeepHeightBand](../functions/BattleRange_KeepHeightBand.md), [BattleRange_MarkLinePasses](../functions/BattleRange_MarkLinePasses.md), [BattleRange_MarkConeAbility](../functions/BattleRange_MarkConeAbility.md), [BattleRange_FilterSides](../functions/BattleRange_FilterSides.md), [g_BattleRangeMarks](../globals/g_BattleRangeMarks.md), [g_BattleTileTable](../globals/g_BattleTileTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every area an ability covers is built by one function, BattleRange_MarkArea, from the ability's action record: the targeting preview, the hit list as the action resolves, the forecast, the AI's trial of each aim tile and a charged release all ask it. Its shapes are the diamond, a single tile, one or three lines from the user, and the cone of ability 220.

## Behavior

- V: the preview (TileOverlay_Update), the camera of the turn order (Battle_TimelineFocusCamera) and the resolve (BattleAct_BuildResult -> BattleAction_GetRangeInfo) call BattleRange_ApplyShape; the AI's trial of an action is the same resolve (Ai_SimulateActionOnTargets -> BattleAct_BuildResult, also for the charged actions it releases in the trial, BattleAction_ReleaseCharged).
- I: a charged action builds its area again when it goes off, from where the units stand then.
- V: for an ability (command kinds 0 and 6, the terrain command 4, and kind 7 for an item whose record byte 5 is 5) BattleRange_ApplyShape hands the work to BattleRange_MarkArea; an ability whose action record byte 3 or 6 has bit 0x20 never reaches it (BattleAction_GetRangeInfo flags the one unit its weapon reaches instead, sub_140280170).
- V: the area is written twice: a mark per tile in g_BattleRangeMarks (5 bytes a tile, byte 0 the mark, byte 1 a keep flag used by the passes) and, at the end, bit 0x80 of byte 5 of each tile record; the readers of the area read the bit.
- V: the record's bytes that shape it: byte 1 the radius of the diamond (0xFF the whole map), byte 2 the vertical reach (half steps x 2), byte 3 bit 0x20 the centre tile alone, byte 4 bits 0x02 / 0x04 the user's tile as centre and the three / one line passes, 0x01 the user's tile left out, 0x20 the upper level only, 0x80 / 0x40 keep allies / enemies; ability 220 is a cone.
- I: the shapes are fixed in code; none is given by a list of tiles, and a shape the code does not know (the eight tiles around the user, a cone for another ability) cannot be made from the record alone.
- V (seen live 2026-12-19): the preview draws an orange square on each tile whose byte 5 has 0x80; only units on those tiles get a result from the action.

## Open questions

What sub_140280A98 and sub_140280850 mark for the item, throw, jump and other command kinds.
