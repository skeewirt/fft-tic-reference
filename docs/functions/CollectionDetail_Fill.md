# CollectionDetail_Fill

- **Address:** `0x140169068`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CollectionDetail_Fill(void *screen, int index)`
- **Callers:** sub_140167C9C, sub_140168AD8
- **Callees:** NxdTable_GetRowById, GuiImage_SetIconById, UIGadgetFFTOVScrollText_Refit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the Collection detail panel for the entry at a list index.

## Behavior

- V: returns early when the open tab (dword +48) is above 1; row = NxdTable_GetRowById(121, entry id).
- V: tab 0 plays 'Treasure' on the node at +792, tab 1 'Unexplored' (frame value 4 / 5 into the node at +800); a 'Hide' branch for other tabs exists but is not reached after the early return.
- V: the text at +808 = name (+0x14); the text at +824 = description (+0x18), then UIGadgetFFTOVScrollText_Refit on the scroll block at +840; the icon = GuiImage_SetIconById(screen + 1192 + 136 x tab, icon +0x10).

## State touched

- Calls: [NxdTable_GetRowById](NxdTable_GetRowById.md), [GuiImage_SetIconById](GuiImage_SetIconById.md), [UIGadgetFFTOVScrollText_Refit](UIGadgetFFTOVScrollText_Refit.md)
- Reads: [g_CollectionTable](../globals/g_CollectionTable.md)

## Referenced by

- Appears in flows: [CollectionEntryToScreenLists](../flows/CollectionEntryToScreenLists.md)

## Open questions

None recorded.
