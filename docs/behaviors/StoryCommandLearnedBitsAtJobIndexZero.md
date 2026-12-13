# StoryCommandLearnedBitsAtJobIndexZero

- **Kind:** observed behaviour
- **Scope:** engine (battle ability lists, AI, crystal roll)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [UnitWork_ApplyJobRow](../functions/UnitWork_ApplyJobRow.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [Unit_IsSetAbilityLearned](../functions/Unit_IsSetAbilityLearned.md), [Unit_RollAbilityLearning](../functions/Unit_RollAbilityLearning.md), [Job_IdToIndex](../functions/Job_IdToIndex.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A story character keeps the learned bits of its own job at job index 0, where a generic unit keeps Squire's; the battle lists find them through the unit's own command (+402), and a command set that is neither a generic job's nor the unit's own counts every ability as learned.

## Behavior

- V: Job_IdToIndex maps every job below 74 to index 0; UnitWork_ApplyJobRow writes the own job's command set to +402 for a byte below 0x4A or 162 / 163, 0 for every other unit.
- V: Unit_ListLearnedSetAbilities and Unit_IsSetAbilityLearned read sets 5..23 from index set - 5, set 224 from job 160's or the own job's index, a set equal to +18 or +402 from index 0, and count every place of any other set as learned.
- V (seen live 2026-12-13): a unit with the generic female byte and +402 = 0, as a Knight with set 29 as its second command and none of index 0's bits set, listed all five Holy Sword abilities; with +402 = 29 the command showed 'Unable to use', and with place 0 of index 0 set it listed Judgment Blade alone.
- V: the crystal roll (Unit_RollAbilityLearning) rolls index 0 only between units of the same byte, with that byte's own job for a byte below 0x80 or 0xA2 / 0xA3 and Squire (74) otherwise; seen live 2026-12-13 by a direct call: two units of byte 0x81 rolled group 0 as job 74.
- I: a generic unit given a story character's command set as its second command uses every ability of it.

## Open questions

? whether any stock battle gives a generic unit a story command set (the entry files were not searched for it).
