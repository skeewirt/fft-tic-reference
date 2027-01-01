# BookShelf_Build

- **Address:** `0x140166058`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BookShelf_Build(__int64 screen, __int64 a2, __int64 a3, __int64 a4)`
- **Callers:** sub_140165C18
- **Callees:** Book_IsAvailable, BookShelf_Fill, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gathers the books that are available and fills the shelf.

## Behavior

- V: builds a count and arrays of five: the ids, the sort key of each row (+0x08), and whether g_BookProgressWords (56 bytes a book, ids below 5) is above 0, which is the bookmark.
- V: BookShelf_Fill receives them and does the sorting, lowest key first.

## State touched

- Calls: [Book_IsAvailable](Book_IsAvailable.md), [BookShelf_Fill](BookShelf_Fill.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [BookShelf_OnAction](BookShelf_OnAction.md)

## Notes

Was sub_140166058.

## Open questions

None recorded.
