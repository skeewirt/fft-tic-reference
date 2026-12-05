# CollectionLists_Build

- **Address:** `0x1401677B8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CollectionLists_Build(void *screen)`
- **Callers:** sub_140162F00
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, SceneVar_Read, sub_1401CA39C, PairList_SortBySecond

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the two Collection lists (treasures and unexplored lands) of the Collection screen from the obtained entries.

## Behavior

- V: clears two list vectors of the screen (the screen at +88 + 32 x i, i = 0..1; begin / end / capacity qwords at +96 / +104 / +112 of each).
- V: for every Collection row id j from 0 to the row count - 1 whose scene variable (event_var, +0xC) reads non-zero (SceneVar_Read), pushes the dword pair {j, sort_order (+0x20)} into the list picked by category (+0x8).
- V: sorts each list with PairList_SortBySecond and sets bit i of the screen's dword at +80 when list i is not empty.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [SceneVar_Read](SceneVar_Read.md), [PairList_SortBySecond](PairList_SortBySecond.md)
- Reads: [g_CollectionTable](../globals/g_CollectionTable.md)
- Writes: [IdSortPair](../structs/IdSortPair.md)

## Referenced by

- Appears in flows: [CollectionEntryToScreenLists](../flows/CollectionEntryToScreenLists.md)
- Observed behaviours: [ChronicleColumnsNeverRead](../behaviors/ChronicleColumnsNeverRead.md)

## Notes

Reads Collection category, event_var and sort_order only. The row id stays in the list entry; later reads (CollectionList_DrawRow, CollectionDetail_Fill) look the row up again by that id.

## Open questions

? where the screen's tab switch sets the active list (read in CollectionDetail_Fill as the dword at +48).
