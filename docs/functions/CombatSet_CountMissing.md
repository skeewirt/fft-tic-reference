# CombatSet_CountMissing

- **Address:** `0x140333884`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint32_t CombatSet_CountMissing(char set)`
- **Callers:** sub_140336F5C, sub_140337B84
- **Callees:** Inventory_AddCount

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts the items of a combat set the selected unit could not put on from the inventory.

## Behavior

- V: for each of the set's five items (menu record +442 + 88 * set + 2k) above 0: the inventory count (Inventory_AddCount(id, 0)) must be at least 1 when the unit does not already wear it in that kind (word +84 + 2k), else at least 0; each item short of that counts one.

## State touched

- Calls: [Inventory_AddCount](Inventory_AddCount.md)

## Notes

Was sub_140333884. Read in IDA (2026-12-11).

## Open questions

None recorded.
