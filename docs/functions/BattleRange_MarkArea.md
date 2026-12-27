# BattleRange_MarkArea

- **Address:** `0x140280B40`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleRange_MarkArea(const void *action)`
- **Callers:** BattleRange_ApplyShape
- **Callees:** AbilityAction_GetRecord, BattleRange_SpreadDiamond, BattleRange_KeepHeightBand, BattleRange_MarkConeAbility, BattleRange_MarkLinePasses, BattleRange_FilterSides, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks every tile of an ability's effect area: it reads the ability's action record, marks the area around its centre in the range marks (g_BattleRangeMarks) and flags the area's tiles (bit 0x80 of byte 5 of each tile record). Every ability area the game uses is built here: the targeting preview, the hit list of an action as it resolves, the AI's trial of each aim tile, and a charged action's release.

## Behavior

- V: the action block is copied to the stack; the acting slot is byte 0 and the ability or item id is the signed word at +2.
- V: the ability record is fetched through AbilityAction_GetRecord and its bytes +1, +2, +3, +4 and +6 drive the area shape.
- V: the record's bits choose the passes: the diamond (BattleRange_SpreadDiamond), the height band (BattleRange_KeepHeightBand), the line passes (BattleRange_MarkLinePasses), the cone of ability 220 (BattleRange_MarkConeAbility) and the side filter (BattleRange_FilterSides).
- V: the map cells are addressed through the tile block at 0x140D8DCB0 with a stride of eight bytes (image base + 0xD8DCB5, the height byte); the flag byte at +6 of each cell is tested.
- V: the range marks are g_BattleRangeMarks (0x1418004E0, 5 bytes a tile, 256 tiles a level, both levels up to 0x141800EE0): bytes 0 and 1 of every tile are cleared first (or byte 0 set to 1 on every tile for a radius of 0xFF). When the area is centred on a unit, the centre comes from the unit's record (+0x4F x, +0x50 y, +0x51 bit 0x80 level).
- V: the final pass sets bit 0x80 of byte 5 of every tile record whose mark (byte 0, or byte 1 after the side filter) is not 0 and whose byte 6 has neither 0x01 nor 0x02, clears it on the others (both levels, 0x1000 bytes of tile records), and returns how many it set; the routine ends with the /GS check at 0x14041FAE0 (__security_check_cookie).
- V: record byte +6 bit 0x20 makes byte +3 read as 0x20 and keeps only bits 0x39 of byte +4; BattleAction_GetRangeInfo sends such an ability (and one whose byte +3 has 0x20) to sub_140280170 instead of here.
- V: byte +1 of the action record is the area radius (read at 0x140280BAD): 0xFF marks every tile of the map (0x140280C9B); any other value sets the centre tile's mark to radius + 1 (0x140280CC9) and spreads a diamond of that radius (BattleRange_SpreadDiamond, called at 0x140280D15).
- V: byte +2 (read at 0x140280BB5) is the vertical tolerance passed with the centre tile's height to sub_14027EA18.
- V: byte +3 (read at 0x140280BA8) bit 0x20 skips the diamond spread and the height band: the area is the centre tile alone; when record byte +6 has bit 0x20 set, byte +3 is treated as 0x20 and byte +4 is masked with 0x39 first.
- V: byte +4 bits: 0x02 or 0x04 centre the area on the acting unit's own tile (otherwise on the target unit's tile when the block's target kind is 6, else on the tile stored in the block); 0x01 clears the mark on the acting unit's tile afterwards; 0x04 and 0x02 also run the line passes (BattleRange_MarkLinePasses with 1: one line toward the target; with 3: that line and the two to its sides; not for ability 220); 0x20 makes the height band look at the upper level only; 0x80 (allies) and 0x40 (enemies) run the side filter.
- V: abilities 329 and 220 are special-cased by id: 329 clears the marks of tiles whose height byte +3 is 0x20 or more, and 220 is a cone toward the target as deep as its range (BattleRange_MarkConeAbility), then the height band again.
- V: the function returns the number of tiles whose bit 0x80 it set in the tile table, or -1 when the centre is off the map or its tile record's byte +6 has bit 0 set.
- I: so the game's own areas are the diamond (any radius, or the whole map), one tile, the lines from the user (one, or three) and the one cone of ability 220; no area is given as a list of tiles.
- V (seen live 2026-12-19): the targeting preview draws the tiles whose byte 5 has 0x80 after this function (an orange tile each), and only units on those tiles receive the action's result.
- V (2026-12-26): byte 1 of the centre's mark is set before the spread, and once more at the tile named by the low byte of the centre's index alone (0x140280CF8). A level has 256 marks, so that is the centre's column on the lower level.

## State touched

- Calls: [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [BattleRange_SpreadDiamond](BattleRange_SpreadDiamond.md), [BattleRange_KeepHeightBand](BattleRange_KeepHeightBand.md), [BattleRange_MarkConeAbility](BattleRange_MarkConeAbility.md), [BattleRange_MarkLinePasses](BattleRange_MarkLinePasses.md), [BattleRange_FilterSides](BattleRange_FilterSides.md)

## Referenced by

- Called by: [BattleRange_ApplyShape](BattleRange_ApplyShape.md)
- Observed behaviours: [AbilityActionFlagBits](../behaviors/AbilityActionFlagBits.md), [AbilityActionRecordBytesAndTheirReaders](../behaviors/AbilityActionRecordBytesAndTheirReaders.md), [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md), [AiAimsAreasFromTheRadius](../behaviors/AiAimsAreasFromTheRadius.md), [MoveCodeKeepsTileNumbersInSixteenBits](../behaviors/MoveCodeKeepsTileNumbersInSixteenBits.md)

## Notes

Whole function read (912 bytes); its helpers read 2026-12-19.

The unit record fields named here (+0x4F, +0x50, +0x51, +0x63, +0x1EE) are read through absolute addresses (g_PreviewUnitTable plus the offset, e.g. byte_141853D2F for +0x4F), and the bit 0x80 tests as shifts by 7 or sign tests, so the numbers do not appear as operands. The tile table is reached as byte_140D8DCB2..B6 (its bytes 2 to 6), not as 0x140D8DCB0.

## Open questions

None recorded.
