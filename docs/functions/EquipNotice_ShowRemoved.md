# EquipNotice_ShowRemoved

- **Address:** `0x14012A59C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *EquipNotice_ShowRemoved(void *list_child)`
- **Callers:** CombatSet_FreeItems, sub_1403358FC
- **Callees:** sub_1402ADD24, sub_1402AE0EC, sub_14029DA78, sub_1402AE138, GUICore_FocusNode

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the 'Removed From' notice (the item, then the unit it was taken from) for the first queued row, or the first two when both carry the same item, and takes them off the queue.

## Behavior

- V: reads the queue at +1808 (begin) / +1816 (end) of the Status screen list object's +104 child; it reads the first row with no check that the queue holds one (with nothing queued, begin is null: an access fault at 0x14012A5D2, seen 2026-12-12).
- V: a second row with the same item (+80) is shown with it; the shown rows are removed from the queue's front (memmove).

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md)

## Referenced by

- Called by: [CombatSet_FreeItems](CombatSet_FreeItems.md)

## Notes

Was sub_14012A59C. Read in IDA (2026-12-12).

## Open questions

? whether the game itself can reach it with an empty queue (a set item no party unit holds).
