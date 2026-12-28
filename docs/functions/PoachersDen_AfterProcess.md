# PoachersDen_AfterProcess

- **Address:** `0x1401AFC20`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `unsigned __int64 PoachersDen_AfterProcess(void *den, int row, int quantity)`
- **Callers:** PoachersDen_OnCommand
- **Callees:** PoachStock_Add, PoachList_Build, PoachList_ApplySort, GUIList_SetCount, sub_1401B1944

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the processed carcasses out of the stock and draws the list again.

## Behavior

- V: PoachStock_Add(the row's poach id (+24), -quantity), then PoachList_Build and PoachList_ApplySort; the amount goes back to 1 when the number of rows changed.

## State touched

- Calls: [PoachStock_Add](PoachStock_Add.md), [PoachList_Build](PoachList_Build.md), [PoachList_ApplySort](PoachList_ApplySort.md), [GUIList_SetCount](GUIList_SetCount.md)

## Notes

Was sub_1401AFC20.

## Open questions

None recorded.
