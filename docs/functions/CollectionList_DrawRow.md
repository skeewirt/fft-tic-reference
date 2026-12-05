# CollectionList_DrawRow

- **Address:** `0x140168C28`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int *CollectionList_DrawRow(void *screen, int *list, void *item)`
- **Callers:** sub_140168AD8
- **Callees:** NxdTable_GetRowById, GUINode_PlayState, GUITextNode_SetTextExpandedTemp

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one row of a Collection list: the name and the row's picture frame.

## Behavior

- V: for the list item (UI component kind 10 inside a list of kind 9 / 51) plays state 'Default', looks the row up by the list entry's id, sets the text part (UI name slot +5000) to the name (+0x14).
- V: node 'ListImage' plays 'Collection' and its image part 'ImageCollection' (kind 2) gets frame = list_image (+0x24); node 'New' plays 'Hide'.

## State touched

- Calls: [NxdTable_GetRowById](NxdTable_GetRowById.md), [GUINode_PlayState](GUINode_PlayState.md), [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md)
- Reads: [g_CollectionTable](../globals/g_CollectionTable.md)

## Referenced by

- Appears in flows: [CollectionEntryToScreenLists](../flows/CollectionEntryToScreenLists.md)

## Open questions

None recorded.
