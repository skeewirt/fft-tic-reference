# EquipNotice_FillRemovedRow

- **Address:** `0x14028A0B0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint8_t EquipNotice_FillRemovedRow(void *row, int unit, int kind, int item)`
- **Callers:** CombatSet_FreeItems
- **Callees:** FixedString64_Assign

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one row of the 'Removed From' notice (84 bytes) for taking an item from a party unit's equipment word.

## Behavior

- V: answers 0 and writes nothing unless the unit's word +84 + 2 * kind holds the item.
- V: row +68 = kind, +73 = 1 when the unit's byte +359 is set, +74 = 1 for a hand when both hand words are equal, +64 = unit, +0 = the unit's name (FixedString64_Assign from the menu record's +294); answers 1.
- V: CombatSet_FreeItems starts the row zeroed to +64, +64 = -1 (8 bytes), +72 = 0, and puts the item at +80 after the call.

## State touched

- Calls: [FixedString64_Assign](FixedString64_Assign.md)

## Referenced by

- Called by: [CombatSet_FreeItems](CombatSet_FreeItems.md)

## Notes

Was sub_14028A0B0. Read whole in IDA (2026-12-12).

## Open questions

None recorded.
