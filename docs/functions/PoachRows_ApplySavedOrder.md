# PoachRows_ApplySavedOrder

- **Address:** `0x1401ABE14`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachRows_ApplySavedOrder(void *screen, PoachRowList *list)`
- **Callers:** PoachHeldList_Refresh, PoachHeldList_Resort, PoachHeldList_SendIds
- **Callees:** sub_1402AA904, sub_140134DA8, sub_1401CAC8C, sub_1401CAB50

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a Poachers' Den list of 24-byte rows in the order the player chose: by the Den's order list, by its sort list, or by poach id.

## Behavior

- V: the list is {allocator, begin, end, capacity} of 24-byte rows whose dword +0 is the poach id; with no row it returns at once.
- V: the mode comes from the screen's sort menu (sub_1402AA904 on the manager chain's +120 object, then sub_140134DA8): 0 and 12 sort the rows by poach id (an insertion sort); 2 hands the list to sub_1401CAC8C and 9 to sub_1401CAB50 (both look rows up in table 0xEC to sort by a PoachItem field); 8 walks the order list (base of the item new flags + 619) and every other mode the sort list (+716).
- V: a list walk takes the list's ids in turn (it stops at the first 0 or after 96) and swaps the row with that id into the next place from the front; a row whose id is in neither list stays after the placed ones, in the order it had.
- V: it writes neither list.

## State touched

- Calls: [sub_140134DA8](sub_140134DA8.md), [sub_1401CAC8C](sub_1401CAC8C.md), [sub_1401CAB50](sub_1401CAB50.md)
- Reads: [g_PoachOrder](../globals/g_PoachOrder.md), [g_PoachSort](../globals/g_PoachSort.md)

## Referenced by

- Called by: [PoachHeldList_Refresh](PoachHeldList_Refresh.md), [PoachHeldList_Resort](PoachHeldList_Resort.md), [PoachHeldList_SendIds](PoachHeldList_SendIds.md)

## Notes

Name is ours (was sub_1401ABE14). The 24-byte row: {poach id, 0, index, 0, held count, 0}.

## Open questions

? the mode numbers' menu labels.
