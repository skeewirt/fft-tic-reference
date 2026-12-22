# Unit_GrowStats

- **Address:** `0x140278C1C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_GrowStats(uint8_t *unit, int down)`
- **Callers:** Unit_LevelUpFromExp, Battle_ApplyActionResult, BattleUnitEditor_Run
- **Callees:** Unit_BuildInnateStatuses

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves a battle unit's five raw stats (HP, MP, Speed, PA, MA) by one level, up or down, and builds the unit's derived values again.

## Behavior

- V: the raw stats are the five 24-bit numbers from +0x7B; each has its growth byte at +0x8A + 2 x stat (a growth of 0 counts as 1).
- V: step = raw / (level byte +0x29 + growth); down 0 adds it, any other value takes it away; the sum is held at 0xFFFFFF.
- V: it does not write the level. Unit_LevelUpFromExp calls it before it raises the level (the old level divides); Battle_ApplyActionResult writes the new level first (the new level divides), so its level down divides by the same number the level up from EXP did.
- V: then Unit_BuildInnateStatuses(unit, 0) builds the unit again (Unit_ApplyEquipment makes the new maxima), and HP (+0x30) and MP (+0x34) are trimmed to their maxima (+0x32, +0x36): a level gained does not heal, it only raises the maximum.
- V (seen live 2026-12-22): a unit at 83 maximum HP went to 86 with a level gained in battle.

## State touched

- Calls: [Unit_BuildInnateStatuses](Unit_BuildInnateStatuses.md)
- Reads: [UnitWorkRecord](../structs/UnitWorkRecord.md)

## Referenced by

- Called by: [BattleUnitEditor_Run](BattleUnitEditor_Run.md), [Battle_ApplyActionResult](Battle_ApplyActionResult.md), [Unit_LevelUpFromExp](Unit_LevelUpFromExp.md)

## Notes

The name is ours (IDB: sub_140278C1C).

## Open questions

None recorded.
