# Battle_AwardUnitJp

- **Address:** `0x14028338C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Battle_AwardUnitJp(int unit_slot, uint32_t *out_jp)`
- **Callers:** BattleAction_AwardAndClear
- **Callees:** sub_1402175F8, SceneVar_Read, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, Unit_LevelUpFromExp, Job_IdToIndex, Unit_AwardJobJp

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the acting battle unit the EXP and JP of the action in play and every other battle unit its share of the JP, and reports what was given.

## Behavior

- V: the first argument is the unit slot and the second a pointer to a 4-byte report (EXP, JP, the new level, the new job level); it is zeroed at entry.
- V: returns -1 when sub_1402175F8(0) is non-zero or dword_14186AFF8 is set; returns 0 without an award when the action earned nothing (the flag byte 0x1407B078B, set by BattleResult_RaiseActionExp, is 0).
- V: a unit marker of 0xFF, unit +0x61 bit 0x60, unit +0x62 bit 0x81 or job 0xA1 / 0xA4 gives no award (returns -1).
- V: the battle's JP percent starts at 100; while g_ShopModeGate is set it is read from the battle's nxd EntryNo row (key: scene variable 50), column jp_percent_by_mode, element [g_ConfigData+196] (the play mode), when the list is long enough and the element is not 0. Stock lists: [130, 130, 130] or [130, 145, 130].
- V: EXP: the action's EXP (the byte 0x1407B078A, 0..99) times 100 / 100 (a fixed percent in the code at 0x1402834F9), added to the unit's EXP byte (+0x28) and capped at 255; Unit_LevelUpFromExp then gives at most one level. The EXP is reported in byte 0 and the level, when it rose (or when 0x1407B07B6 is set), in byte 2.
- V: units flagged +6 bit 0x20 get the EXP but no JP. For the others: base JP = level / 4 + 8 + 2 x the level of the current job (the nibble at +228), 0 when the EXP byte is 0.
- V: every other battle unit (slots 0..20) gets base / 4 JP in the same job through Unit_AwardJobJp, which keeps only units of the same side (+494 & 0x30) and of the right gender for Bard / Dancer (job index 17 / 18); the battle's JP percent does not apply to this share.
- V: the acting unit gets base x the battle's JP percent / 100, then x 3 / 2 when +153 has bit 0x40 (the support ability JP Boost), else x 1.5 when +504 has bit 0x800 (JP Boost from an equipment attribute, ItemAttributeRow flag25); reported in byte 1, and the new job level in byte 3 when it changed.
- V: rounding of the two boosts: the support path multiplies the award by 3 in integers and halves it with a signed shift corrected toward zero (the award is never negative, so it rounds down); the equipment path converts the award to a float, multiplies it by the constant 1.5 at 0x140722E0C (g_FloatOneAndHalf) and truncates. Both give the same award for every award below 2^24.
- V: the two paths join at 0x1402835FF, where ebp still holds base x the battle's percent (the award before the boost is that / 100) and edi the boosted award.
- V: only the acting unit's award is boosted: the quarter every other unit gets is given before, from the unboosted base.
- V: Unit_AwardJobJp receives the whole award; byte 1 of the report gets only its low byte.
- V: seen live (2026-11-29, battle percent 130): base 10 -> 13 before the boost; base 16 -> 20; base 12 -> 15 with neither flag.
- V: seen live (2026-11-29, a random battle at Zeklaus Desert, battle percent 130): a level-1 Chemist hitting an enemy got 13 JP and every other unit 2 JP in Chemist.
- I: this is the battle's per-action award path: it runs from the battle result notifier and writes the per-job totals.
- V: its one caller, BattleAction_AwardAndClear (the end of an action and of the reactions after it), passes the selected unit (sub_1402607C0: the scene unit whose slot is dword_140CF873C, the unit whose turn it is) and that scene unit's block +462: the action's EXP goes to the unit whose turn it is (read 2026-12-21).

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [Unit_LevelUpFromExp](Unit_LevelUpFromExp.md), [Job_IdToIndex](Job_IdToIndex.md), [Unit_AwardJobJp](Unit_AwardJobJp.md)

## Referenced by

- Called by: [BattleAction_AwardAndClear](BattleAction_AwardAndClear.md)
- Observed behaviours: [AnActionEarnsExpAndJpOnlyWhenItChangedItsTarget](../behaviors/AnActionEarnsExpAndJpOnlyWhenItChangedItsTarget.md), [BattleActionJpFormulaAndSpillover](../behaviors/BattleActionJpFormulaAndSpillover.md)

## Notes

Whole function read (728 bytes). The writers it calls are the job-state writers.

## Open questions

None recorded.
