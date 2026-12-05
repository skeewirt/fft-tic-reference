# PoachHeldList_Resort

- **Address:** `0x1401AB268`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachHeldList_Resort(void *screen)`
- **Callers:** the screen's sort input
- **Callees:** PoachRows_ApplySavedOrder, GUIComponentList_GetItemComponent, sub_1401AB768, sub_1401AB1B8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Re-sorts the screen's held-carcass list after the sort mode changed and redraws every row.

## Behavior

- V: PoachRows_ApplySavedOrder(screen, screen +6056), then for each row calls the screen's notifier (screen +16 vtable +48) with (screen, 4, index, id) and, when the row's component (GUIComponentList_GetItemComponent of screen +2480) is of type 10, refills it (sub_1401AB768); then sub_1401AB1B8(screen, 0).

## State touched

- Calls: [PoachRows_ApplySavedOrder](PoachRows_ApplySavedOrder.md), [GUIComponentList_GetItemComponent](GUIComponentList_GetItemComponent.md)

## Notes

Name is ours (was sub_1401AB268).

## Open questions

None recorded.
