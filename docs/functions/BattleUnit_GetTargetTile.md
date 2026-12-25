# BattleUnit_GetTargetTile

- **Address:** `0x140280FB4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool BattleUnit_GetTargetTile(int slot, uint32 *tile)`
- **Callers:** BattleRange_FilterSides, Battle_BuildTargetList
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a battle unit's tile number and whether an area should leave it out.

## Behavior

- V: writes x + 256 x level + width x y of the unit's record (+0x4F, +0x51 bit 0x80, +0x50) to *tile.
- V: returns 1 (leave it out) for an empty record (+1 = 0xFF), a unit with status byte +0x61 & 0x44 or +0x62 & 0x01 (I: Crystal, Jumping, Chest), else bit 0x40 of record +0x1B4.
- V: KO (+0x61 & 0x20) is not among the tests, so a KO'd unit on a marked tile is in every area's target list (Battle_BuildTargetList); seen live 2026-12-20: an area heal aimed at a KO'd unit's tile resolved on it and on the units beside it, and the formula decided each one's result.

## Referenced by

- Called by: [BattleRange_FilterSides](BattleRange_FilterSides.md), [Battle_BuildTargetList](Battle_BuildTargetList.md)

## Notes

The unit record fields named here (+0x4F, +0x50, +0x51, +0x63, +0x1EE) are read through absolute addresses (g_PreviewUnitTable plus the offset, e.g. byte_141853D2F for +0x4F), and the bit 0x80 tests as shifts by 7 or sign tests, so the numbers do not appear as operands.

## Open questions

None recorded.
