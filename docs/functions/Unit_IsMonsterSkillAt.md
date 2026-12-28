# Unit_IsMonsterSkillAt

- **Address:** `0x14030EE00`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Unit_IsMonsterSkillAt(unsigned __int8 side, int x, int y, unsigned __int8 height)`
- **Callers:** Unit_HasMonsterSkillNeighbor
- **Callees:** BattleUnit_BuildCursorRecord, Unit_HasStatusGroup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether the unit on a tile is one whose support ability opens a neighbouring monster's fourth ability.

## Behavior

- V: the unit there counts when it is on the same side, has bit 0x80 of +0x9B (ability 478), none of the statuses of group 4 (Unit_HasStatusGroup), and stands within 5 half-steps of height.
- V: answers 0 while g_BattleStateGate is not 0.

## State touched

- Calls: [BattleUnit_BuildCursorRecord](BattleUnit_BuildCursorRecord.md), [Unit_HasStatusGroup](Unit_HasStatusGroup.md)

## Referenced by

- Called by: [Unit_HasMonsterSkillNeighbor](Unit_HasMonsterSkillNeighbor.md)

## Notes

Was sub_14030EE00.

## Open questions

None recorded.
