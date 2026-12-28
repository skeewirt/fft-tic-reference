# BookShelf_RefreshBookmarks

- **Address:** `0x1401662B0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 BookShelf_RefreshBookmarks(__int64 screen, __int64 a2, __int64 a3, __int64 a4)`
- **Callers:** sub_140165A74
- **Callees:** Book_IsAvailable, GUINode_FindState, GUINode_PlayState, UIName_Key, NxdTable_GetRowById

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows or hides the bookmark of each book on the shelf.

## Behavior

- V: gathers the available books as BookShelf_Build does and plays ShowBookmark or HideBookmark on each place; the books are not placed again.

## State touched

- Calls: [Book_IsAvailable](Book_IsAvailable.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [UIName_Key](UIName_Key.md), [NxdTable_GetRowById](NxdTable_GetRowById.md)

## Notes

Was sub_1401662B0.

## Open questions

None recorded.
