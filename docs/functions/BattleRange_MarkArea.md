# BattleRange_MarkArea

- **Address:** `0x140280B40`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleRange_MarkArea(const void *action)`
- **Callers:** BattleRange_ApplyShape
- **Callees:** AbilityAction_GetRecord, sub_14027EBF8, sub_14027EA18, sub_14027F874, sub_140281014, sub_140280ED0, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks every tile of an action effect area: it reads the ability action record, builds the area offsets for the shape, and sets them relative to the target tile.

## Behavior

- V: the action block is copied to the stack; the acting slot is byte 0 and the ability or item id is the signed word at +2.
- V: the ability record is fetched through AbilityAction_GetRecord and its bytes +1, +2, +3, +4 and +6 drive the area shape.
- V: the shape bits select one of the offset builders (sub_14027EBF8, sub_14027EA18, sub_14027F874, sub_140281014), and the tile set is applied through sub_140280ED0.
- V: the map cells are addressed through the tile block at 0x140D8DCB0 with a stride of eight bytes (image base + 0xD8DCB5, the height byte); the flag byte at +6 of each cell is tested.
- V: the party and unit tables at 0x141800EE0 and 0x1418004E0 are consulted when the area is centred on a unit rather than a tile.
- V: the final pass sets or clears bit 0x80 of the height byte over the 0x1000/8 cells, then the routine ends with the /GS check at 0x14041FAE0 (__security_check_cookie), not a cursor-mask setter.
- I: the byte at record +6 with bit 0x20 selects a shape that is not a simple radius, because the code switches to the direction builders when it is set.
- ?: the names of the individual shapes; the four builders were not decoded here.
- V: byte +1 of the action record is the area radius (read at 0x140280BAD): 0xFF marks every tile of the map (0x140280C9B); any other value sets the centre tile's mark to radius + 1 (0x140280CC9) and spreads a diamond of that radius (BattleRange_SpreadDiamond, called at 0x140280D15).
- V: byte +2 (read at 0x140280BB5) is the vertical tolerance passed with the centre tile's height to sub_14027EA18.
- V: byte +3 (read at 0x140280BA8) bit 0x20 skips the diamond spread (a fixed area); when record byte +6 has bit 0x20 set, byte +3 is treated as 0x20 and byte +4 is masked with 0x39 first.
- V: byte +4 bits: 0x02 or 0x04 centre the area on the acting unit's own tile (otherwise on the target unit's tile when the block's target kind is 6, else on the tile stored in the block); 0x01 clears the mark on the acting unit's tile afterwards; 0x04 and 0x02 also run the two direction passes of sub_140281014 (arguments 1 and 3; not for ability 220); 0x20 is handed to sub_14027EA18 as a flag; 0x80 and 0x40 go to sub_140280ED0.
- V: abilities 329 and 220 are special-cased by id: 329 clears the marks of tiles whose height byte +3 is 0x20 or more, and 220 runs sub_14027F874 for its shape.
- V: the function returns the number of tiles whose bit 0x80 it set in the tile table, or -1 when the centre is off the map or its tile record's byte +6 has bit 0 set.

## State touched

- Calls: [AbilityAction_GetRecord](AbilityAction_GetRecord.md)

## Referenced by

- Called by: [BattleRange_ApplyShape](BattleRange_ApplyShape.md)
- Observed behaviours: [AbilityActionRecordBytesAndTheirReaders](../behaviors/AbilityActionRecordBytesAndTheirReaders.md), [MoveCodeKeepsTileNumbersInSixteenBits](../behaviors/MoveCodeKeepsTileNumbersInSixteenBits.md)

## Notes

Whole function read (912 bytes).

## Open questions

None recorded.
