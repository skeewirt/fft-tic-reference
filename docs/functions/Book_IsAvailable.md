# Book_IsAvailable

- **Address:** `0x140165FCC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool Book_IsAvailable(void *screen, unsigned int book)`
- **Callers:** MenuEntry_IsOffered, MenuEntry_UpdateCompleteMark, BookShelf_Build, BookShelf_RefreshBookmarks, sub_140165AAC
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, SceneVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether a book of the Chronicle is on the shelf.

## Behavior

- V: true when the event variable named by the Book row (table 148, field +0x0C, event_var) is not 0.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [SceneVar_Read](SceneVar_Read.md)

## Referenced by

- Called by: [BookShelf_Build](BookShelf_Build.md), [BookShelf_Open](BookShelf_Open.md), [BookShelf_RefreshBookmarks](BookShelf_RefreshBookmarks.md)

## Notes

Was sub_140165FCC.

## Open questions

None recorded.
