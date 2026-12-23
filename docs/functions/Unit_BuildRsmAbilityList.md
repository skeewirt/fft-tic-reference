# Unit_BuildRsmAbilityList

- **Address:** `0x140278358`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint16 Unit_BuildRsmAbilityList(UnitWork *c, uint16 request, char kinds, void *spawn)`
- **Callers:** Unit_InitAbilitiesFromJob (3)
- **Callees:** Skillset_GetAbility

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers a reaction / support / movement request of a spawn record: a fixed id is returned as is, a 'random' request (>= 0x1FE) picks one of the learned RSM abilities of the unit.

## Behavior

- V: request < 0x1FE: returned unchanged. Units flagged 0x20 at +6 get 0.
- V: walks 20 positions: 0..18 are the jobs 74..92, position 19 the record's secondary set (+19). For positions 0..18 the 3rd learned byte of the job (C +164 + 3 x index) selects slots 16..21 of the job's skillset; abilities 422..453 (reaction), 454..485 (support), >= 486 (movement) are collected by the kind bits.
- V: position 0 takes the spawn record's set (+29) when it is 1..254, else the set of the record's job byte (+0), or of job 74 when that byte is 0x80 or 0x81; a job byte of 0 is skipped.
- V: position 19 counts every slot 16..21 of the secondary set with no learned test, and only when none of positions 0..18 had that same set.
- V: an ability is left out when it is 425 or one of the record's four ability words at +10, +12, +14 and +16.
- V: the pick: one step of the generator at 0x1408E5FC8 (four dwords: t = s0 xor (s0 shifted left 11); the dwords move down one; the new s3 is s3 xor t xor ((t xor (s3 shifted right 11)) shifted right 8)), and the ability at index (new s3 and 0x7FFF) x count / 0x8000; with no candidate it returns 0 and draws nothing.
- V: a spawn record's word is compared with the bound 0x1FE (compare and jump at 0x140278392); the request mask (r9b, reloaded every slot) is tested at the first range test (0x1402784DB), the movement test being id >= 486.

## State touched

- Calls: [Skillset_GetAbility](Skillset_GetAbility.md)

## Referenced by

- Called by: [Unit_InitAbilitiesFromJob](Unit_InitAbilitiesFromJob.md)
- Observed behaviours: [GeneratedUnitPassivesReadOnlySlots16To21](../behaviors/GeneratedUnitPassivesReadOnlySlots16To21.md), [SpawnRecordPassiveWords](../behaviors/SpawnRecordPassiveWords.md)

## Notes

Only generic jobs are walked; this concerns generated units only (a player's unit equips through the job menus). Correction (2026-12-06): an earlier line said positions 0..19 are the jobs 74..93; position 19 is the secondary set. The marker test takes the job byte minus 0x80 and compares it with 1 (0x80 and 0x81 pass), and the division by 0x8000 is a shift right by 15: neither value is a literal in the code.

## Open questions

None recorded.
