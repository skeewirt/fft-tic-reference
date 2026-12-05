# PoachHeldList_SendIds

- **Address:** `0x1401AB3C0`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachHeldList_SendIds(void *screen)`
- **Callers:** sub_1401AC284
- **Callees:** PoachRows_ApplySavedOrder

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a temporary list of the held poach ids in the saved order and hands each id to the screen's notifier.

## Behavior

- V: a local 24-byte list (allocator from qword_143CDAA80 +32) of the poach ids 1..96 with a non-zero count, ordered by PoachRows_ApplySavedOrder; each id goes to screen +16 vtable +48 as (screen, 4, index, id); the list is freed.

## State touched

- Calls: [PoachRows_ApplySavedOrder](PoachRows_ApplySavedOrder.md)

## Notes

Name is ours (was sub_1401AB3C0).

## Open questions

? what the notifier does with the ids.
