# Unit_RollAccrueAmount

- **Address:** `0x140283B78`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `uint8_t Unit_RollAccrueAmount(void)`
- **Callers:** Unit_ApplyAfterMoveBonus
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rolls the EXP or JP amount of an after-move Accrue bonus for g_BattleActingUnit: 1 to its Move, at most 99.

## Behavior

- V: when byte_1437414B0 is not 0xFE it is used as the amount (a forced value); otherwise one step of the battle's xorshift state at 0x1408E5FC8 gives r, and the amount is ((r & 0x7FFF) * Move (+0x42)) >> 15, plus 1.
- V: an amount of 0xFF gives 1; an amount above 99 gives 99.

## Referenced by

- Called by: [Unit_ApplyAfterMoveBonus](Unit_ApplyAfterMoveBonus.md)
- Observed behaviours: [AfterMoveBonusGivesOneOfFour](../behaviors/AfterMoveBonusGivesOneOfFour.md)

## Notes

Whole function read (133 bytes).

## Open questions

? who writes byte_1437414B0 (a value other than 0xFE forces the roll).
