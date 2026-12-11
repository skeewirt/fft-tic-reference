# BUi_CommandAddonFillActionMenu

- **Address:** `0x1401560D0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t BUi_CommandAddonFillActionMenu(void *addon)`
- **Callers:** sub_1400E8728
- **Callees:** GUINode_FindPartByName, GUINode_FindDescendant, JobCommandTable_GetRow, JobCommand_FormatIconPath, GUIWidget_EnsureSlotGroup, UIName_Key, UIName_Assign, UIName_ReleaseKey, GUITextNode_SetString, UIText_Get, AbilityTable_GetRow, GUITextNode_SetTextExpanded, sub_14002620C, sub_1400FE9D0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the four rows of the Abilities menu (ActionMenu, the addon's +80): each row gets the icon and the title of the command named by its token (0xB000 | set).

## Behavior

- V: finds RadioButton01..04 of ActionMenu as parts (kind 12) and as descendants; for each row whose token (addon + 164 + 8 x row) is non-zero, sets the row's visible byte (+144 = 1) and takes set = token - 0xB000 with no mask; a row with token 0 gets +144 = 0.
- V: calls JobCommandTable_GetRow(set) and uses the row without testing it for null: the title text is read at row + 8 + *(int *)(row + 8) (0x14015645A). V (live 2026-11-12): a set id of 254 had no row, the load at 0x14015645A faulted and the game froze when the battle Abilities menu opened.
- V: builds the icon path with JobCommand_FormatIconPath(set), makes sure the widget (addon +24) has that slot group (GUIWidget_EnsureSlotGroup), sets the row's Icon part (kind 2) to it and its Title part (kind 3) to the command's name with GUITextNode_SetString.
- V: set 17 (Geomancy, JobCommand-en row 17) takes a second path: the title is text 3018 expanded with two values, the command's name and the name of the terrain ability under the acting unit (tbl_TerrainProperties of its tile, AbilityTable_GetRow).
- V (seen live 2026-12-09): with three commands the frame keeps its four-row height and the fourth row is empty.
- V: the terrain table byte of the displayed unit's tile is read at 0x1401565C8 (the unit's tile record, kind = byte 0 & 0x3F) and the ability's name comes from AbilityTable_GetRow at 0x1401565D1; the menu text is the command name joined with that ability's name.

## State touched

- Calls: [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [JobCommandTable_GetRow](JobCommandTable_GetRow.md), [JobCommand_FormatIconPath](JobCommand_FormatIconPath.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md), [UIName_Key](UIName_Key.md), [UIName_Assign](UIName_Assign.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [GUITextNode_SetString](GUITextNode_SetString.md), [UIText_Get](UIText_Get.md), [AbilityTable_GetRow](AbilityTable_GetRow.md), [GUITextNode_SetTextExpanded](GUITextNode_SetTextExpanded.md), [sub_14002620C](sub_14002620C.md)

## Referenced by

- Appears in flows: [GeomancyCommandFromMenuToResolution](../flows/GeomancyCommandFromMenuToResolution.md)
- Observed behaviours: [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [SkillsetNamesAndHelpAreKeyedBySetId](../behaviors/SkillsetNamesAndHelpAreKeyedBySetId.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Was sub_1401560D0. The earlier sheet called set 17 the Charge command; the game's table names row 17 Geomancy, and the terrain lookup fits it.

## Open questions

None recorded.
