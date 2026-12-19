# BattleRange_ApplyShape

- **Address:** `0x14027FFE8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleRange_ApplyShape(const void *action)`
- **Callers:** TileOverlay_Update, sub_1401FAA24, sub_1402039C4, sub_140206F90, Battle_TimelineFocusCamera, BattleAction_GetRangeInfo
- **Callees:** memcpy, sub_140280850, sub_140280A98, Item_GetRecord, BattleRange_MarkArea, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the range shape and the effect area of an action to the cursor mask: it resolves the action record or the item path, marks the reachable tiles and then hands the effect area to the area marker.

## Behavior

- V: the action block is copied to the stack and the acting slot must be 0x14 or below; the unit marker at +1 must not be 0xFF.
- V: when the action aims at a unit (block byte +0xA is 6) the target slot at +0xB must be below 0x15, else it returns -1.
- V: the command kind comes from the table at 0x14067E010 and selects the range source in the same way as BattleRange_MarkRing.
- V: by command kind (g_CommandKind of the command byte at +1): 0 and 6 mark the ability's area with BattleRange_MarkArea; 4 (the terrain command) does the same with the terrain's ability; 7 does it with ability item + 38 (the item word at block +8) when that item's record byte 5 is 5, else returns -1; 1, 2, 8, 9 and 10 go to sub_140280A98, 3 to sub_140280850; 5 and 16 return -1; any other kind returns 2. A result of 0 from the marker is returned as 1, -1 as -1, any other count as 0.
- V: BattleRange_MarkArea is called for the effect area of the resolved ability or item.
- V: when the ability id is 0x170 or above the function returns -1 and marks nothing; this is the battle_range_shape gate.
- I: the two range functions split the work: this one owns the shape and the area, the ring marker owns the outer boundary.
- V: the lines and the cone are not chosen here: BattleRange_MarkArea runs them from the ability's record (BattleRange_MarkLinePasses, BattleRange_MarkConeAbility).
- ?: what sub_140280A98 and sub_140280850 mark (the item, throw, jump and other kinds).
- V: for command kind 4 (the terrain command) the ability is tbl_TerrainProperties[tile kind] of the acting unit's tile (record +0x4F, +0x50, +0x51 bit 0x80; the byte is read at 0x1402800C4); an id of 0x170 or more returns -1, otherwise it is stored as the ability word of the action block (0x140280139) before BattleRange_MarkArea runs.

## State touched

- Calls: [sub_140280850](sub_140280850.md), [Item_GetRecord](Item_GetRecord.md), [BattleRange_MarkArea](BattleRange_MarkArea.md)
- Reads: [g_CurrentActionBlock](../globals/g_CurrentActionBlock.md)

## Referenced by

- Appears in flows: [AbilityLifecycle](../flows/AbilityLifecycle.md), [BattleTimelineCameraFlow](../flows/BattleTimelineCameraFlow.md), [GeomancyCommandFromMenuToResolution](../flows/GeomancyCommandFromMenuToResolution.md)
- Called by: [BattleAction_GetRangeInfo](BattleAction_GetRangeInfo.md), [Battle_TimelineFocusCamera](Battle_TimelineFocusCamera.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md), [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [TerrainTableOnlyTheHarmfulBitIsRead](../behaviors/TerrainTableOnlyTheHarmfulBitIsRead.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Whole function read (389 bytes). The 0x170 return is the boundary the X3 in-game trace hit.

The unit record fields named here (+0x4F, +0x50, +0x51, +0x63, +0x1EE) are read through absolute addresses (g_PreviewUnitTable plus the offset, e.g. byte_141853D2F for +0x4F), and the bit 0x80 tests as shifts by 7 or sign tests, so the numbers do not appear as operands.

## Open questions

None recorded.
