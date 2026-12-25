# Formula_LoadEvadeBytes

- **Address:** `0x1403055F0`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_LoadEvadeBytes(void)`
- **Callers:** Formula_01_NormalAttack, Formula_PhysicalEvadeGate
- **Callees:** Item_GetAccessoryRecord, Item_GetRecord, Item_GetShieldRecord, Item_GetWeaponRecord, Unit_GetActionGateState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the hit baseline and the target's four evade bytes before a physical hit is rolled.

## Behavior

- V: the unit is g_BattleActingUnit (the target). It writes the hit baseline g_FormulaBlock +0x0F (0x1407B077F) = 100 and clears the evade bytes 0x1407B0781..0x1407B0783; byte 0x1407B0784 (evade byte 3) = the unit's +0x4B.
- V: a monster (+6 bit 0x20) stops there: only evade byte 3 counts for it.
- V: evade byte 0 = byte 0 of the accessory record of the item at +0x1E when that item's record byte +3 has bit 0x08.
- V: evade byte 1 = the first hand (items +0x20 / +0x22): when the item at +0x20 is a weapon (record +3 bit 0x80) and the target has +0x97 bit 0x40 (ability 447, Parry) with Unit_GetActionGateState returning 0, the weapon record's byte +5; else, when the item at +0x22 is a shield (record +3 bit 0x40), the shield record's byte 0.
- V: evade byte 2 = the same for the other hand (+0x24 / +0x26).
- V: Formula_EvadeByAttackSide then drops evade byte 3 for a hit from the side and bytes 1..3 for a hit from behind.

## State touched

- Calls: [Item_GetAccessoryRecord](Item_GetAccessoryRecord.md), [Item_GetRecord](Item_GetRecord.md), [Item_GetShieldRecord](Item_GetShieldRecord.md), [Item_GetWeaponRecord](Item_GetWeaponRecord.md), [Unit_GetActionGateState](Unit_GetActionGateState.md)

## Referenced by

- Called by: [Formula_05_WeaponAttackNoElement](Formula_05_WeaponAttackNoElement.md), [Formula_PhysicalEvadeGate](Formula_PhysicalEvadeGate.md)
- Observed behaviours: [EvadeCountsByAttackSide](../behaviors/EvadeCountsByAttackSide.md)

## Notes

Read whole in IDA (2026-11-30); this sheet was sub_1403055F0, whose earlier text guessed at the five bytes. I: byte 3 (+0x4B) is the job's own evade. Crosscheck: the weapon bit 0x80 of record +3 is a sign test (cmp byte, 0 / jge), so no 0x80 immediate appears.

## Open questions

None: Unit_GetActionGateState's 0 is a unit that may act where it stands (not disabled, not held back by deep water). Shields, the accessory and byte 3 are loaded without that test.
