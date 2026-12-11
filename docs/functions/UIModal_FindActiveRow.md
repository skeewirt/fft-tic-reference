# UIModal_FindActiveRow

- **Address:** `0x1400FDFF4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIModal_FindActiveRow(UIModalList *list)`
- **Callers:** UI_FrameUpdate (two call sites, 0x1400E3D89 and 0x1400E3DD6)
- **Callees:** GUIOwnerMap_Find, UIName_Key, UIName_Assign, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the first modal row whose first listed add-on is currently showing something visible, and keeps that row's number as the active modal row.

## Behavior

- V: the list is the object UIModal_BuildRecords fills (the function reaches it only through the list pointer: the list is at g_CharaRenderMgr plus 0xAA48, so the manager-relative offsets in this sheet are that base plus the list offset); the 'active row' dword is list +0x410 (manager offset 0xAE58). The function stores the previous value, sets the field to -1 and walks the records in order.
- V: for each record it takes the add-on key in the table of add-on keys at list +0x390 (indexed by the record's first add-on id - 1), finds that add-on's node through the GUI owner map (GUIOwnerMap_Find, g_GUIActorTable) and accepts the record when the node is shown (byte +562) and one of its children is visible with a non-zero draw size; the first accepted record's index becomes the active row.
- V: when the active row changed, the previous record's name binding on its node is cleared and the new one is bound (UIName_Assign / UIName_Key / UIName_ReleaseKey); list +0x414 keeps the key of the bound name.
- V: the table at list +0x390 (manager offset 0xADD8) has no writer in the executable.

## State touched

- Calls: [GUIOwnerMap_Find](GUIOwnerMap_Find.md), [UIName_Key](UIName_Key.md), [UIName_Assign](UIName_Assign.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Notes

Name is ours (IDB: sub_1400FDFF4). The active row is read by UIAddon_OnEventBase to decide which add-ons may work while a modal is up (UIModal column ui_addons).

## Open questions

? how the table at list +0x390 gets filled, since no instruction of the executable writes it (so the modal filter in UIAddon_OnEventBase may never find an active row in play).
