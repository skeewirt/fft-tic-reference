# BattleTile_FromFacingOffset

- **Address:** `0x14030D3F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleTile_FromFacingOffset(const BattleUnitRecord *unit, int right, int ahead, __int16 turn, int *x, int *y, int *level)`
- **Callers:** sub_14030D1CC (a Mime's copy of an action; bit 8 set for a command of kind 9, Jump), sub_1402831D8
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The tile that lies at an offset from a unit, the offset turned with the unit's facing, and which of the tile's two levels is meant.

## Behavior

- V: turn & 3 turns the offset by quarter turns (1: (a, b) to (b, -a), 2: both negated, 3: (-b, a)); the unit's tile (+0x4F, +0x50) is added. Outside the map: the answer is -1.
- V: a level whose tile record byte +6 has bit 0x01 is not there. Neither there: -1; one there: that one.
- V: both there, bit 8 of turn clear: the level whose height byte (+2) is nearer to that of the unit's own tile, on a tie the higher one. Bit 8 set: the higher of the two.

## Referenced by

- Called by: [sub_14030D1CC](sub_14030D1CC.md)

## Notes

Name is ours (was sub_14030D3F0).

## Open questions

None recorded.
