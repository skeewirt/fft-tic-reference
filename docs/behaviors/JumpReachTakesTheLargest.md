# JumpReachTakesTheLargest

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_14027F270](../functions/sub_14027F270.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md), [AbilityKind3_JumpReach](../tables/AbilityKind3_JumpReach.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Jump's reach. `sub_14027F270` starts from a range of 1 tile and a height of 1 map step (8 and 8 for a Mime) and takes the largest range and the largest height among the unit's learned abilities 394..405 of the command. They do not add up.

## Behavior

- V: the height is kept in half steps (twice the table's byte).
- V: of a column with two levels the higher one is tested; when the other level of the unit's own column is a real tile and higher than the unit's, nothing is marked and the answer is 0.
- V: the enemy AI keeps one Jump entry, the last learned ability below 399, and first sieves its targets with that ability's range (`Action_BuildCurrentAction`); the tiles use the largest.

## Open questions

None recorded.
