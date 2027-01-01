# RosterCell_RefreshUnit

- **Address:** `0x1402C2778`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void RosterCell_RefreshUnit(uint8_t unit, char a2, char skip_check, char a4)`
- **Callers:** CombatSet_FreeItems, JobScreen_RefreshAfterChange, sub_14020F538, sub_14020F660, sub_14020FB90, sub_1402C1EA8, sub_1403358FC, sub_14036C198
- **Callees:** PartyUnit_IsGuest, JobRecord_FromJobId, FixedString64_Assign, sub_1402C069C, sub_1402C20F0, SceneUnit_FillSpriteRecord, Unit_BuildPreviewSpriteRecord, sub_1402C25E0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds a party unit's roster cell (job, name, sprite, the combat set badge, the away state) and hands it to the roster.

## Behavior

- V: with skip_check 0, a unit PartyUnit_IsGuest accepts is left alone.
- V: the cell takes the job (JobRecord_FromJobId on +36 / +112), the name (+294), words +0 / +12 / +16 / +18 / +22 / +38 / +40, an away state from +359 (with the days left), the set badge from +375 when it is not 0xFF, +374 and +372.
- V: the sprite record comes from SceneUnit_FillSpriteRecord or Unit_BuildPreviewSpriteRecord; the cell's place is unit / 5, unit % 5.
- V (2026-12-26): unit % 5 and unit / 5 go into the bytes +0xD8 and +0xD9 of the card as the column and row of the light sheet's cell its figure is lit by (behaviour MenuFiguresAreLitByTheirPlaceInTheList). UnitCard_FillBattleValues adds the statuses of a battle unit.
- V: the sprite record's slot is the unit's place in the menus' list, one slot has one picture at a time; the Change Job grid's slots start at 61, the Job Tree's at 80.

## State touched

- Calls: [PartyUnit_IsGuest](PartyUnit_IsGuest.md), [JobRecord_FromJobId](JobRecord_FromJobId.md), [FixedString64_Assign](FixedString64_Assign.md), [sub_1402C20F0](sub_1402C20F0.md), [SceneUnit_FillSpriteRecord](SceneUnit_FillSpriteRecord.md), [Unit_BuildPreviewSpriteRecord](Unit_BuildPreviewSpriteRecord.md)

## Referenced by

- Called by: [CombatSet_FreeItems](CombatSet_FreeItems.md)
- Observed behaviours: [MenuFiguresAreLitByTheirPlaceInTheList](../behaviors/MenuFiguresAreLitByTheirPlaceInTheList.md)

## Notes

Was sub_1402C2778. Read in IDA (2026-12-12).

## Open questions

? the roles of a2 and a4 (a4 0 adds flag 2 for the unit dword_141848B14 names).
