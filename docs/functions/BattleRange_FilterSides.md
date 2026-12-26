# BattleRange_FilterSides

- **Address:** `0x140280ED0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `uint64 BattleRange_FilterSides(uint8 user, char allies, char enemies, char whole_map)`
- **Callers:** BattleRange_MarkArea
- **Callees:** BattleUnit_GetTargetTile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the units of the side an area must not touch out of it, and flags the tiles it keeps.

## Behavior

- V: for each of the 21 battle units that stands on a targetable tile (BattleUnit_GetTargetTile) inside the area (range mark byte 0 not 0): when bits 0x30 of its record byte +0x1EE differ from those of the user's byte +5 it counts as an enemy, else as an ally; the user itself counts as an ally.
- V: an enemy's tile is kept (byte 1 = 1) when `enemies` is set, an ally's when `allies` is set; otherwise the tile's mark is cleared.
- V: with whole_map 0, every other marked tile also gets byte 1 = 1 (empty tiles stay in the area).
- V: BattleRange_MarkArea calls it when the action record's byte 4 has 0x80 or 0x40 (0x80 as allies, 0x40 as enemies, whole_map = the record's area radius 0xFF), and then counts byte 1 instead of byte 0.
- V (2026-12-26): songs (abilities 86 to 92) and dances (93 to 99) have the whole field for an area (radius 0xFF) and this filter: a song keeps the user's side, the singer with it, a dance the other side. The marks belong to tiles, not to units.

## State touched

- Calls: [BattleUnit_GetTargetTile](BattleUnit_GetTargetTile.md)

## Referenced by

- Called by: [BattleRange_MarkArea](BattleRange_MarkArea.md)
- Observed behaviours: [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md)

## Notes

0x80, 0x40 and 0xFF are the caller's (BattleRange_MarkArea passes its record bits as the arguments). The unit record fields named here (+0x4F, +0x50, +0x51, +0x63, +0x1EE) are read through absolute addresses (g_PreviewUnitTable plus the offset, e.g. byte_141853D2F for +0x4F), and the bit 0x80 tests as shifts by 7 or sign tests, so the numbers do not appear as operands.

## Open questions

None recorded.
