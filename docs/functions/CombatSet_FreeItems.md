# CombatSet_FreeItems

- **Address:** `0x140333640`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *CombatSet_FreeItems(char set)`
- **Callers:** sub_140336F5C, sub_140337B84
- **Callees:** sub_1403331F8, Inventory_AddCount, Party_FindItemWearer, sub_14028A0B0, sub_1401C996C, sub_140288590, sub_1402C2778, sub_14012A59C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Empties the selected unit's five equipment slots and, for each item of a combat set the inventory lacks, takes it off the party unit that wears it.

## Behavior

- V: sub_1403331F8(kind, 0, 1) for kinds 0..4 (each item goes back to the inventory).
- V: the set's items are the five words at the menu record +442 + 88 * set (+376 + 88 * set is the set record, items at its +66).
- V: for an item whose inventory count is short, Party_FindItemWearer finds a wearer; when sub_14028A0B0 accepts the move a notice row (84 bytes) is queued on the Status screen's list object (+1800 of its +104 child); sub_140288590(wearer, kind, 0) and sub_1402C2778(wearer, 0, 0, 0) take the item off that unit.
- V: ends with sub_14012A59C on the Status screen's list object +104 child when present.

## State touched

- Calls: [sub_1403331F8](sub_1403331F8.md), [Inventory_AddCount](Inventory_AddCount.md), [Party_FindItemWearer](Party_FindItemWearer.md), [sub_140288590](sub_140288590.md)

## Notes

Was sub_140333640. Read in IDA (2026-12-11).

## Open questions

? what sub_14028A0B0 decides; ? the notice row it queues.
