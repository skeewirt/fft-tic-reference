# Unit_ApplyAfterMoveBonus

- **Address:** `0x14030C5A0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Unit_ApplyAfterMoveBonus(uint8_t *unit)`
- **Callers:** sub_14020435C
- **Callees:** Battle_ResultReset, Unit_HasStatusGroup, Unit_RollAccrueAmount

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a unit that has just moved the one after-move bonus its movement bits ask for: an HP heal, an MP heal, an EXP roll or a JP roll, written into the unit's own result block.

## Behavior

- V: it stores the unit as g_BattleActingUnit and the unit's result block (+0x1BE) as g_BattleActionBlock, writes the unit's +0x1BC into byte 0x1407B0761, and clears the result with Battle_ResultReset.
- V: it returns -1 and gives nothing while Unit_HasStatusGroup(unit, 4) answers non-zero.
- V: the four bonuses are an else-if chain over the movement bits, in this order: +0x9C bit 0x01 (ability 493, Lifefont), +0x9D bit 0x80 (494, Manafont), +0x9D bit 0x40 (495, Accrue EXP), +0x9D bit 0x20 (496, Accrue JP). Only the first one set is given, so a unit with two of them gets one.
- V: Lifefont: result +8 (HP heal) = (max HP +0x32 + 9) / 10, result kind +39 = 0x40. Manafont: result +12 (MP heal) = (max MP +0x36 + 9) / 10, kind 0x10.
- V: Accrue EXP: result +42 = Unit_RollAccrueAmount(), doubled when the unit's +0x99 has bit 0x20 (ability 464, EXP Boost); kind 0x01.
- V: Accrue JP: result +43 = Unit_RollAccrueAmount(), doubled when +0x99 has bit 0x40 (ability 463, JP Boost), else, when the dword +0x1F8 has bit 0x800, doubled through a float addition; kind 0x01.
- V: the +0x9D bit 0x80 (Manafont) is tested as the sign of the +0x9D byte, so the constant 0x80 does not appear.
- V: returns 0 after a bonus and 0 when none applies.

## State touched

- Calls: [Unit_HasStatusGroup](Unit_HasStatusGroup.md), [Unit_RollAccrueAmount](Unit_RollAccrueAmount.md)

## Referenced by

- Observed behaviours: [AfterMoveBonusGivesOneOfFour](../behaviors/AfterMoveBonusGivesOneOfFour.md)

## Notes

Whole function read (354 bytes). The bits are the ones Unit_BuildAbilityBits sets from the equipped movement word, so the chain decides only when something else sets more than one of the four bits.

## Open questions

? what status group 4 holds; ? the meaning of the +0x1F8 bit 0x800 (another JP doubling source).
