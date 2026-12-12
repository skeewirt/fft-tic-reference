# CombatSet_FreeItems

- **Address:** `0x140333640`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *CombatSet_FreeItems(char set)`
- **Callers:** sub_140336F5C, sub_140337B84
- **Callees:** sub_1403331F8, Inventory_AddCount, Party_FindItemWearer, EquipNotice_FillRemovedRow, EquipNotice_RowsGrowInsert, Party_SetSlotItem, RosterCell_RefreshUnit, EquipNotice_ShowRemoved

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Empties the selected unit's five equipment slots and, for each item of a combat set the inventory lacks, takes it off the party unit that wears it.

## Behavior

- V: sub_1403331F8(kind, 0, 1) for kinds 0..4 (each item goes back to the inventory).
- V: the set's items are the five words at the menu record +442 + 88 * set (+376 + 88 * set is the set record, items at its +66).
- V: for an item whose inventory count is short, Party_FindItemWearer finds a wearer; when EquipNotice_FillRemovedRow accepts the move a notice row (84 bytes) is queued on the Status screen's list object (+1800 of its +104 child: allocator, begin, end, capacity; EquipNotice_RowsGrowInsert when full); Party_SetSlotItem(wearer, kind, 0) and RosterCell_RefreshUnit(wearer, 0, 0, 0) take the item off that unit.
- V: ends with EquipNotice_ShowRemoved on the Status screen's list object +104 child when present, which reads the first queued row unchecked: run with nothing queued, the game faults (seen 2026-12-12).

## State touched

- Calls: [sub_1403331F8](sub_1403331F8.md), [Inventory_AddCount](Inventory_AddCount.md), [Party_FindItemWearer](Party_FindItemWearer.md), [EquipNotice_FillRemovedRow](EquipNotice_FillRemovedRow.md), [EquipNotice_RowsGrowInsert](EquipNotice_RowsGrowInsert.md), [Party_SetSlotItem](Party_SetSlotItem.md), [RosterCell_RefreshUnit](RosterCell_RefreshUnit.md), [EquipNotice_ShowRemoved](EquipNotice_ShowRemoved.md)

## Notes

Was sub_140333640. Read in IDA (2026-12-11); the notice row and its reader 2026-12-12.

## Open questions

None recorded.
