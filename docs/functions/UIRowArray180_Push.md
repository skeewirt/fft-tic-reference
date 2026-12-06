# UIRowArray180_Push

- **Address:** `0x1401C8D80`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIRowArray180_Push(void *array, const void *row)`
- **Callers:** JobPageList_AddRow, sub_14012F138
- **Callees:** sub_1401CC578

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Appends a 180-byte row to a growable row array (begin, end, capacity at +8, +16, +24).

## Behavior

- V: when end (+16) equals capacity (+24) it calls sub_1401CC578 (the grow path); otherwise it copies the 180 bytes to end and moves end by 180.

## Referenced by

- Called by: [JobChangeAddon_OpenAbilityTab](JobChangeAddon_OpenAbilityTab.md), [JobPageList_AddRow](JobPageList_AddRow.md)

## Notes

Name is ours (was sub_1401C8D80). The layout is the usual begin / end / capacity triple. sub_1401CC578 is reached by a tail jump, not a call.

## Open questions

None recorded.
