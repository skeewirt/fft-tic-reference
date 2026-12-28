# BattleUnit_BuildCursorRecord

- **Address:** `0x140281248`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleUnit_BuildCursorRecord(uint8_t *out, int unit_slot)`
- **Callers:** sub_1401FC044, sub_1401FC234, sub_1401FDD7C, sub_140262B20, sub_140280170, sub_1402804D8, sub_140280850, sub_14030ED60, sub_14030EE00
- **Callees:** none found

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the seven-byte cursor record a unit contributes to the targeting display: slot and flags, level, terrain height and the tile the cursor should sit on.

## Behavior

- V: the first argument is the seven-byte output record and the second is the unit slot; the record is cleared first.
- V: a slot above 0x14, a unit marker of 0xFF at +1, unit +0x61 bit 0x40 or unit +0x62 bit 1 make it return with the record cleared but for out +3 = 0x80.
- V: out +0 is unit +0x4F, out +1 is unit +0x50, and out +2 combines bit 7 of unit +0x51 with bit 7 of the caller flags.
- V: out +3 is the slot, with bit 0x20 (not a mount) set for every job outside 94..96, the Chocobo jobs (sub al, 5Eh then a compare with 2 at 0x1402812B7), and bit 0x40 set when another present record stands on the same tile and layer; it is 0x80 instead when the unit whose height is used has status byte +0x61 bit 0x20 (KO).
- V: when another unit shares the tile and bit 0x20 is set (the unit is not a mount), the height fields are taken from that other unit (the test at 0x14028135B).
- V: out +4 is a base of 6 (8 when another unit shares the tile), or 4 (6 when shared) when the height unit's +0x63 has bit 0x02 or 0x04; out +5 is the tile height from the map cell, adjusted for slope and that unit's flags.
- V: out +6 adds the base to the height and is the final cursor height.
- I: the callers read only bit 7 of out +3 (the callers found were checked for this in a code study, not re-read here).
- V: the map cell is found through the tile block at 0x140D8DCB0, indexed by the unit tile coordinates and the layer, at a stride of eight bytes.
- V: the cell bytes +2 and +3 carry the terrain height and the low five bits of the move cost used in the adjustment.
- I: the record is a cursor placement request, because the callers are the range, target and panel paths and the last byte is a screen height.
- I: bit 0x20 has the meaning it has in the move range's blocker table (Battle_MoveRangeSetup): not a unit the acting unit may ride.

## State touched

- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [Unit_HasMonsterSkillNeighbor](Unit_HasMonsterSkillNeighbor.md), [Unit_IsMonsterSkillAt](Unit_IsMonsterSkillAt.md)
- Observed behaviours: [MountsAreTheChocoboJobRange](../behaviors/MountsAreTheChocoboJobRange.md), [SomeUnitNumbersShareTheirByteWithFlags](../behaviors/SomeUnitNumbersShareTheirByteWithFlags.md), [ThrustAndBlowBodies](../behaviors/ThrustAndBlowBodies.md)

## Notes

Whole function read (492 bytes). The output layout is read from the writes; the semantic names of the height fields come from the cursor-range study.

## Open questions

None recorded.
