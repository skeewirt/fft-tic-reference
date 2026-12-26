# Battle_BuildTargetList

- **Address:** `0x140282754`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_BuildTargetList(uint8_t list[21], uint8_t *actor)`
- **Callers:** BattleAct_BuildResult, BattleAction_BuildReaction
- **Callees:** BattleUnit_GetTargetTile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the battle slots of the units that stand on the marked tiles of an action.

## Behavior

- V: walks records 0..20; a record is listed when its slot byte (+1) is not 0xFF, BattleUnit_GetTargetTile does not refuse it and its tile has bit 0x80 of tile byte +5 set.
- V: with the dword at 0x1411A7024 zero the list is in record order; otherwise it is ordered by the tile distance (difference in x plus difference in y) from the acting unit, nearest first, equal distances in record order.
- V: the rest of the 21-byte list is filled with 0xFF; returns the number of units listed.
- V: the dword is set to 1 by BattleRange_MarkConeAbility (0x14027F897) and BattleRange_MarkLinePasses (0x140281068).
- V (2026-12-26): the marks are bit 0x80 of a tile's byte +5 (the first one at 0x140D8DCB5, 8 bytes a tile).

## State touched

- Calls: [BattleUnit_GetTargetTile](BattleUnit_GetTargetTile.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [BattleAct_BuildResult](BattleAct_BuildResult.md)
- Observed behaviours: [AnActionAppliesToAtMostSixteenTargets](../behaviors/AnActionAppliesToAtMostSixteenTargets.md), [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md)

## Notes

Behavior: AnActionAppliesToAtMostSixteenTargets.

## Open questions

None recorded.
