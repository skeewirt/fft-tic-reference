# Formula_AdjustEvadeForTargetStatus

- **Address:** `0x14030573C`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `char Formula_AdjustEvadeForTargetStatus(void)`
- **Callers:** Formula_05_WeaponAttackNoElement, Formula_PhysicalEvadeGate, Formula_MagicEvadeGate
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Evade-setup step: clears the four evade bytes or halves the baseline byte according to status bits of the target.

## Behavior

- V: the unit is `g_BattleActingUnit` (the unit hit). The evade dword at 0x1407B0781 is zeroed when its byte +0x61 has bit 0x01 or 0x08, or its +0x65 has 0x14, or +0x64 has 0x02, or +0x62 has 0x10.
- V: the baseline byte at 0x1407B077F is halved when byte +0x61 has bit 0x02.
- V (status numbering: status s is bit 0x80 >> (s & 7): of byte +0x61 + (s >> 3)): the evade bytes go for Readying (4, +0x61 0x08), Performing (7, +0x61 0x01), Confusion (11, +0x62 0x10), Stop (30, +0x64 0x02), Sleep (35, +0x65 0x10) and Disable (37, +0x65 0x04); the baseline is halved for Evading (6, +0x61 0x02).

## Referenced by

- Called by: [Formula_05_WeaponAttackNoElement](Formula_05_WeaponAttackNoElement.md), [Formula_MagicEvadeGate](Formula_MagicEvadeGate.md), [Formula_PhysicalEvadeGate](Formula_PhysicalEvadeGate.md)
- Observed behaviours: [EvadeCountsByAttackSide](../behaviors/EvadeCountsByAttackSide.md)

## Notes

Disassembly read for the unit register. Crosscheck: the 0x80 in the status numbering rule is the formula, not an operand of this function.

## Open questions

None.
