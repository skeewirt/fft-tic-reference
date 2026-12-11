# Formula_EvadeByAttackSide

- **Address:** `0x140305788`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_EvadeByAttackSide(void)`
- **Callers:** Formula_PhysicalEvadeGate, Formula_05_WeaponAttackNoElement
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Which side the target is hit from (front, side, back) and the evade bytes that count from there.

## Behavior

- V: from the tile differences target - caster (x +0x4F, y +0x50) and the target's facing (+0x51 & 0x0F: 0 = -y, 1 = -x, 2 = +y, 3 = +x) it stores 0 (front), 1 (side) or 2 (back) in byte 0x1407B0785.
- V (seen live 2026-12-11, Mandalia): a target on (5, 1) attacked from (6, 1): facing 3 (+x) gave 0 (front) and the evade bytes 0 / 5 / 13 / 10 (all kept, hit 74 %); facing 1 (-x) gave 2 (back) and 0 / 0 / 0 / 0 (hit 100 %).
- V: along the larger difference: facing toward the caster = front, facing away = back, else side; on an exact diagonal it is front when the target faces either direction toward the caster, else side; on the same tile, back.
- V: side: evade byte 3 (0x1407B0784, the unit's +0x4B) is cleared; back: evade bytes 1 and 2 (the two hands) are cleared too. Evade byte 0 (the accessory) counts from every side.

## Referenced by

- Called by: [Formula_05_WeaponAttackNoElement](Formula_05_WeaponAttackNoElement.md), [Formula_PhysicalEvadeGate](Formula_PhysicalEvadeGate.md)
- Observed behaviours: [EvadeCountsByAttackSide](../behaviors/EvadeCountsByAttackSide.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140305788. The hit chances by side seen in play (front 62 / 80 / 82 %, side and back 100 %) follow from the target's evade bytes, not from a percent of their own. Crosscheck: +0x4B is read by Formula_LoadEvadeBytes, named here for what evade byte 3 holds.

## Open questions

None recorded.
