# EquipNotice_RowsGrowInsert

- **Address:** `0x1401C996C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint64_t EquipNotice_RowsGrowInsert(void *rows, void *where, const void *row)`
- **Callers:** CombatSet_FreeItems
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Inserts one 84-byte notice row into a growable array when it is full: a new buffer of 1.5 times the capacity (at least one more row), the row copied in at its place and the old rows around it.

## Behavior

- V: the array is four words: allocator (its vtable +16 allocates), begin, end, capacity; rows are 84 bytes (80 bytes and a dword).
- V: CombatSet_FreeItems calls it when end equals capacity; otherwise it copies the row to end and adds 84 itself.

## Referenced by

- Called by: [CombatSet_FreeItems](CombatSet_FreeItems.md)

## Notes

Was sub_1401C996C. Read in IDA (2026-12-12).

## Open questions

None recorded.
