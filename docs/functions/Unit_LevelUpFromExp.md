# Unit_LevelUpFromExp

- **Address:** `0x140278AD8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_LevelUpFromExp(uint8_t *unit)`
- **Callers:** Battle_AwardUnitJp, Battle_ApplyActionResult
- **Callees:** Unit_GrowStats

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a battle unit one level when its EXP has reached 100, and drops the rest of its EXP.

## Behavior

- V: returns 0 when the EXP byte (+0x28) is below 100.
- V: at level 99 or more (+0x29 >= 0x63) the EXP is set to 99 and nothing else happens (returns 0).
- V: otherwise it calls Unit_GrowStats(unit, 0) with the old level still in +0x29, sets the EXP to 0 and the level to level + 1, and returns 1: one level per call, so EXP above 100 is lost.
- V: Battle_AwardUnitJp calls it right after adding the action's EXP (capped at 255) and shows the new level when it returns 1.

## State touched

- Calls: [Unit_GrowStats](Unit_GrowStats.md)

## Referenced by

- Called by: [Battle_AwardUnitJp](Battle_AwardUnitJp.md)

## Notes

The name is ours (IDB: sub_140278AD8).

## Open questions

None recorded.
