# BattleSpoils_Award

- **Address:** `0x1402C9F78`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void BattleSpoils_Award(void)`
- **Callers:** sub_1402C53F0 (the victory page task)
- **Callees:** BattleSpoils_Collect, Item_CountOwnedAndEquipped, Item_GetRecord, SceneVar_Read, SceneVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the party the spoils of a won battle: the units' gil and items, through an award list the victory page shows.

## Behavior

- V: calls BattleSpoils_Collect on the block at 0x14376CEE0, then builds an award list (count dword_14376CD38; per entry a kind dword at 0x14376CF20, a value at 0x14376CF60 and a sale value at 0x14376CFA0): first the gil of spoils +44 (kind 1) when it is not 0, then each listed item (kind 0).
- V: for each item: when Item_CountOwnedAndEquipped says 99 or more are held, a quarter of the item's price (Item_GetRecord word +8, shifted right by 2) is stored as the entry's sale value and added to the gil (scene variable 44); otherwise the item's count in g_InventoryCounts goes up by 1.
- V: the gil entry adds its value to scene variable 44 (the gil).
- V: the award list is what the victory page lists as the spoils: its one caller, the victory page task sub_1402C53F0 (call at 0x1402C54AA), calls it first and then passes each entry's kind and value to sub_1400EAFD0, which draws entries 0..3 only.
- V: the kind, value and sale arrays are 0x40 bytes apart, so the list holds 16 entries; the page shows four of them.

## State touched

- Calls: [BattleSpoils_Collect](BattleSpoils_Collect.md), [Item_GetRecord](Item_GetRecord.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md)
- Writes: [g_InventoryCounts](../globals/g_InventoryCounts.md)

## Referenced by

- Called by: [sub_1402C53F0](sub_1402C53F0.md)
- Observed behaviours: [EntryUnitsCarryVictorySpoils](../behaviors/EntryUnitsCarryVictorySpoils.md), [ItemStackOfNinetyNineIsCheckedByEachCaller](../behaviors/ItemStackOfNinetyNineIsCheckedByEachCaller.md), [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md)

## Notes

The level gil (spoils +48) is not paid here: the victory page task adds it to scene variable 44 right after this call. The item id is masked to 9 bits for the price lookup. Replaces the older hand-written sheet sub_1402C9F78, which took the function for an inventory snapshot.

## Open questions

? whether a battle can list more than 16 entries (gil plus up to 21 collected items would be 22; no bound check was seen in the loop).
