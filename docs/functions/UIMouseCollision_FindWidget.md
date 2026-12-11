# UIMouseCollision_FindWidget

- **Address:** `0x1400FE40C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `GUIWidget *UIMouseCollision_FindWidget(int key)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, UITable_GetRow, GUICore_FindWidgetByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the widget a UIMouseCollision row belongs to.

## Behavior

- V: row = UIMouseCollision (329) of the key; its +8 (ui_addon, read at 0x1400FE48A) is a UIAddon key; the UIAddon row's path is turned into a name key and looked up with GUICore_FindWidgetByKey.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [UITable_GetRow](UITable_GetRow.md), [GUICore_FindWidgetByKey](GUICore_FindWidgetByKey.md)

## Notes

Name is ours. The battle input constructor (BattleInput_Ctor) builds the same list for the battle's mouse handling. UIMouseCollision +0 and the +4 string are never read.

## Open questions

None recorded.
