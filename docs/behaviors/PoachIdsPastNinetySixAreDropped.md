# PoachIdsPastNinetySixAreDropped

- **Kind:** observed behaviour
- **Scope:** engine (Poachers' Den, poach ids)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [Poach_GiveResult](../functions/Poach_GiveResult.md), [PoachList_Build](../functions/PoachList_Build.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Poachers' Den keeps its stock per poach id (a PoachItem row) in fixed arrays of 97 entries (ids 1..96). A poach whose id is above 96 gives nothing: no item, no gil.

## Behavior

- V: the stores are g_PoachCount (0x1411A7A1A, a byte per poach id, at most 99), g_PoachOrder (0x1411A7A7B) and g_PoachSort (each 97 bytes, the ids in display order) and g_PoachNewFlags (0x1411A7B3D, 2 bytes per id); GameState_ResetParty clears them.
- V: Poach_GiveResult takes the poach id from the poacher's job row (poach_item, or poach_item_rare on about 1 in 8 draws) and calls the stock add (sub_1400D6FB0) when the id is above 96 or its count is below 99; otherwise it pays the PoachItem row's price / 2 in gil.
- V: sub_1400D6FB0 does nothing for an id above 96 (both of its branches test id <= 0x60), so such a poach is lost; for ids 1..96 it adds to the count (at most 99) and, when the count goes from 0 to non-zero, inserts the id into the order and sort lists.
- V: the item new flags (g_ItemNewFlags 0x1411A7810, 261 x 2 bytes) and these four stores are one 1,007-byte area (522 + 97 + 97 + 97 + 194) that the game copies whole, as in the save copy (+36,974 shop_new, +37,496 poach_item_num, +37,593 poach_item_get_order, +37,690 poach_item_sort, +37,787 poach_item_new): SaveWork_PackFromLive 0x140219424, SaveWork_UnpackToLive 0x14021B38A, SaveWork_UnpackToLive_Repair 0x14021E21D, Battle_SnapshotLiveState (0x140279DE3 restore, 0x140279FDD write; the snapshot keeps it at +33,051), Checkpoint_Save 0x1402CF67A and Checkpoint_Restore 0x1402CFFA9 (seven unrolled copies of 7 x 128 + 111 bytes). Four functions reach the stores from the flags' base (PoachStock_Add, sub_1401ABE14, sub_1401AEEF0, sub_140346524); the others use their own addresses.
- V: PoachList_Build lists poach ids 1..96 with a non-zero count (loop bound 0x60 / 0x61), each entry built from its PoachItem row (item +0x2C, price +0x24, sell price +0x28); the list itself is a growing vector, so only the bound and the 97-entry stores hold it to 96. sub_1401AAD50 and sub_1401AB3C0 also read g_PoachCount by poach id.
- V: the per-item den store g_PoachersDenStock (0x1411A7700, a byte per item id) is a separate thing that this build never fills: its only mutator PoachersDen_AddStock is called only by Shop_BuildItemList with a change of 0, and every other reference copies or resets the whole array.

## Open questions

None recorded.
