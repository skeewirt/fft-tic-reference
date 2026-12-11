# AchievementArrayChecksMarkLists

- **Kind:** observed behaviour
- **Scope:** engine (achievements)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [AchievementArray_FindListEntry](../functions/AchievementArray_FindListEntry.md), [GameAchievementManager](../structs/GameAchievementManager.md), [AchievementArrayElement](../structs/AchievementArrayElement.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Some achievement conditions look up (list key, value) pairs in AchievementArray rows and mark the matching element in a byte array of the achievement manager.

## Behavior

- V: ten call sites pass a row key (1..6), a list key (81 for row 6, 83 for rows 1..5) and a value; the returned element index addresses a mark byte array of the achievement manager (sizes 26 / 16 / 12 / 7 / 10 at manager +3444 / +3470 / +3486 / +3498 / +3505).
- V: two of the sites (0x1400DD748 / 0x1400DD7AC and 0x1400DDBCC / 0x1400DDDC8) set the mark only when the byte was clear; the others return 1 on the first sighting.
- V: the checks sit beside the achievement condition classes (the nearby type descriptors name AchievementFacilityPoachProcess, AchievementJobFirstJobChange and AchievementFacilityEmploy), so the arrays are consulted by achievement conditions, not by the achievement save system.
- V: AchievementArray columns +0x00, +0x04 and +0x14 are never read.

## Open questions

? the meaning of the list keys 81 / 83 and of the value ids (10..245; the Achievement table's keys run 0..50, so they are not Achievement keys).
