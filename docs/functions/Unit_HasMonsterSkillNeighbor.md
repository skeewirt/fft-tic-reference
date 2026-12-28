# Unit_HasMonsterSkillNeighbor

- **Address:** `0x14030ED60`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Unit_HasMonsterSkillNeighbor(BYTE *unit)`
- **Callers:** sub_14030EC48, PartyUnit_FillFromWorkRecord, sub_140226E44, sub_1402C4D1C, sub_1402DE564, sub_14033B420
- **Callees:** BattleUnit_BuildCursorRecord, Unit_IsMonsterSkillAt

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts the units beside a monster that let it use its fourth ability.

## Behavior

- V: the sum of Unit_IsMonsterSkillAt over the four tiles (x - 1, x + 1, y - 1, y + 1) with the unit's own side; not 0 = the fourth ability is open.
- V: sub_14030EC48 lists slot 3 of a monster's command only then; the status windows ask it to show the fourth ability.

## State touched

- Calls: [BattleUnit_BuildCursorRecord](BattleUnit_BuildCursorRecord.md), [Unit_IsMonsterSkillAt](Unit_IsMonsterSkillAt.md)

## Notes

Was sub_14030ED60.

## Open questions

None recorded.
