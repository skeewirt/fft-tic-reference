# EquipDetailParam_SetNode

- **Address:** `0x1401261F0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void EquipDetailParam_SetNode(StatusScreen *screen, int row, int value, int sign)`
- **Callers:** StatusScreen_SetSummary, StatusScreen_ShowStatDeltas
- **Callees:** sub_14028F46C, GUINode_FindPartByName, sub_14028F5E4, UITable_GetRowByKey, sub_14028F754, FormatArgs_Push, sub_140126360, sub_14028F528

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets one parameter line of the status screen: the UIUnitStatusNumParam text formatted with the value.

## Behavior

- V: the line's node is screen +576 + 8 x row; nothing happens when it is null.
- V: a text area is bound to the node's 'Text00' text part (kind 3); its text id is the ui_text (+0x8) of UIUnitStatusNumParam (table 197) row key row - 5 (0 when the row is missing); the value is pushed as a number argument and the text is refreshed.
- V: then sub_140126360(screen, row, sign) runs and the local text area is destroyed.
- V: StatusScreen_ShowStatDeltas calls it for rows 6..20 (keys 1..15) with the stat value and its sign class (0 / 1 / 2).

## State touched

- Calls: [GUINode_FindPartByName](GUINode_FindPartByName.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [FormatArgs_Push](FormatArgs_Push.md)

## Referenced by

- Called by: [StatusScreen_SetSummary](StatusScreen_SetSummary.md), [StatusScreen_ShowStatDeltas](StatusScreen_ShowStatDeltas.md)
- Observed behaviours: [EquipDetailParameterLists](../behaviors/EquipDetailParameterLists.md)

## Notes

The name says 'EquipDetail' but its callers are the status screen's stat lines.

## Open questions

? what sub_140126360 does with the sign class (I: the line's colour by the sign of the change).
