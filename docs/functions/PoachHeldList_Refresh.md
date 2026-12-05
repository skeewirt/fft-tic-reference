# PoachHeldList_Refresh

- **Address:** `0x1401AAD50`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachHeldList_Refresh(void *screen, char flag)`
- **Callers:** sub_1401ABB0C, sub_140338060
- **Callees:** PoachRows_ApplySavedOrder, GUIList_SetCount, sub_1401AB1B8, sub_14028F754, sub_1402A5054

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds a Den screen's list of held carcasses (24-byte rows) and shows it.

## Behavior

- V: clears the screen's list (screen +6056: allocator, +6064 begin, +6072 end, +6080 capacity), then for poach ids 1..96 with a non-zero count (g_PoachCount) appends a row {id, 0, index, 0, count, 0}, growing the vector through the allocator's alloc (+16) and free (+24).
- V: then PoachRows_ApplySavedOrder(screen, list), GUIList_SetCount(screen +2424, row count, ...), sub_1401AB1B8 (the rows) and sub_14028F754 (screen +4904).

## State touched

- Calls: [PoachRows_ApplySavedOrder](PoachRows_ApplySavedOrder.md), [GUIList_SetCount](GUIList_SetCount.md)

## Notes

Name is ours (was sub_1401AAD50).

## Open questions

? which Den screen owns this list (the Process and Sell lists are PoachList_Build's 48-byte rows).
