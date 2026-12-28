# PoachersDen_AfterSale

- **Address:** `0x1401AFDE4`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `unsigned __int64 PoachersDen_AfterSale(void *den, int quantity)`
- **Callers:** PoachersDen_OnCommand
- **Callees:** PoachStock_Add, PoachList_Build, PoachList_ApplySort, GUIList_SetCount, PoachSell_FillRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The same after a sale of carcasses.

## Behavior

- V: the row is the sale part's (its +216); the stock is lowered, the list built and sorted again and redrawn.

## State touched

- Calls: [PoachStock_Add](PoachStock_Add.md), [PoachList_Build](PoachList_Build.md), [PoachList_ApplySort](PoachList_ApplySort.md), [GUIList_SetCount](GUIList_SetCount.md), [PoachSell_FillRow](PoachSell_FillRow.md)

## Notes

Was sub_1401AFDE4.

## Open questions

None recorded.
