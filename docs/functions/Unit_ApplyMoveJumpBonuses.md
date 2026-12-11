# Unit_ApplyMoveJumpBonuses

- **Address:** `0x140277C58`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void Unit_ApplyMoveJumpBonuses(UnitWork *unit, int keepHpMp)`
- **Callers:** sub_1402760E8, Unit_ReloadFromJobRow, Unit_ReloadFromJobRowEx
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds the Move and Jump bonuses of the unit's movement ability bits to Move (+0x42) and Jump (+0x43) and caps them; with keepHpMp 0 it first fills HP and MP to their max.

## Behavior

- V: keepHpMp 0: HP (+0x30) = max HP (+0x32) and MP (+0x34) = max MP (+0x36).
- V: the bits are byte +0x9C: 0x80 Move +1, 0x40 Move +2, 0x20 Move +3, 0x10 Jump +1, 0x08 Jump +2, 0x04 Jump +3; they add up when several are set.
- V: Move is capped at 252 (mov edx, 0FCh at 0x140277CCC) and Jump at 7 (mov edx, 7 at 0x140277CD8), 16-bit compares, stored as bytes.
- V: the other two Jump caps of 7 are in Unit_ApplyEquipment (r13d, which also seeds its seven-slot loop count) and in Battle_MoveRangeSetup (an address computation of r9 + 7 with r9 = 0 after its loop); Move is capped at 253 and 124 there.
- V (seen live 2026-11-30, a battle unit with Jump written to 10 in memory and all three Jump caps raised to 12): the move-range scratch held Jump 10 and horizontal jump 5 when Move opened.

## Referenced by

- Called by: [sub_1402760E8](sub_1402760E8.md)
- Observed behaviours: [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md)

## Notes

151 bytes, read whole. A leaf (no stack frame). Crosscheck: bit 0x80 is tested through the sign of the byte (a test of the register with itself, then a move on not-negative), so no 0x80 operand appears.

## Open questions

None recorded.
