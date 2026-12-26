# EmptyUnitRecordsKeepTheirNumber

- **Kind:** observed behaviour
- **Scope:** engine (battle unit records)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [Battle_BuildRosterTeam](../functions/Battle_BuildRosterTeam.md), [Battle_AddJoinedUnit](../functions/Battle_AddJoinedUnit.md), [SceneObject_FindByUnitIndex](../functions/SceneObject_FindByUnitIndex.md), [BattleMenus_ListUnits](../functions/BattleMenus_ListUnits.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle unit record says twice which record it is. Only the first of the two bytes says whether anybody is in it.

## Behavior

- V: +0x1BC is the record's number and is written for every record gone through, before it is known whether a unit goes in: Battle_PlaceEntryUnits (0x1402713AE), Battle_BuildRosterTeam (0x140270D70, and 0x140270F93 for the records it leaves empty), Battle_AddJoinedUnit (0x140270FF4, 0x14027102B).
- V: +1 is the same number while a unit is in the record and 0xFF when nobody is.
- V: some code takes the unit's number from +1, some from +0x1BC. The menus' records, the units' tags and the turn panel use +1.

## Open questions

None recorded.
