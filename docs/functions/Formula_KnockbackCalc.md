# Formula_KnockbackCalc

- **Address:** `0x140304DC0`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_KnockbackCalc(void)`
- **Callers:** Formula_55_RushBasicPhysical, Formula_CritRoll
- **Callees:** sub_140283AB8, Knockback_PickLandingLayer

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out the tile a hit target is knocked back to and queues it as a request.

## Behavior

- V: runs only when g_ActionTargetCount (0x1407B078F, the action's target count) is 1, so an action with several targets pushes none back; the target is not the caster, the target's +0x05 bit 0x04 is clear, +0x1B4 is 0 and (+0x05 & 3) != 3.
- V: the direction is along the larger of the two tile differences between caster and target (tiles at +0x4F / +0x50; a tie goes to y; no knockback on the caster's own tile); direction 0 = -y, 1 = -x, 2 = +y, 3 = +x.
- V: Knockback_PickLandingLayer gives the layer of the tile one step away (0 or 1) or refuses it (off the map, higher than the target, no headroom, occupied).
- V: that tile (g_BattleTileTable, layer x 256 + y x map width + x) is then refused when byte +6 has bit 0x02, its depth (+3 bits 5..7, compared as +3 >= 20h) is not 0, its slope (+3 & 1Fh) is above 2, or its terrain (+0 & 3Fh) is 18 or 28.
- V: on success g_FormulaBlock +0x20 = 0x81 when sub_140283AB8(target) is not negative or the target's +0x63 bits 0x06 are set, else 0x82; the request bytes at 0x1407B076C, 0x1407B076D, 0x1407B076E get the new x, y and layer, and R+18 |= 0x4000.
- V: everything it writes is one place for the whole action (the landing tile, the kind, the fall, and the pushed unit's number at 0x1407B0792, which Knockback_PickLandingLayer writes); only the flag 0x4000 stands in the target's own result.
- V: with bit 7 of the kind still set the next Battle_ResolveAction works out a fall (Battle_FallDamage), whatever its target is.

## State touched

- Calls: [Knockback_PickLandingLayer](Knockback_PickLandingLayer.md)

## Referenced by

- Called by: [Formula_CritRoll](Formula_CritRoll.md)

## Notes

Source: block B47. 386 bytes, read whole (again 2026-11-30). Called by Formula_CritRoll and Formula_55_RushBasicPhysical. Terrains 18 and 28 are the two the move range treats apart (18 a stop only for some units, 28 never a stop). The fall (in half-steps) goes to 0x1407B0791 in Knockback_PickLandingLayer.

## Open questions

? the exact meaning of 0x81 versus 0x82 (I: the knockback kind) and of the +0x1B4 test.
