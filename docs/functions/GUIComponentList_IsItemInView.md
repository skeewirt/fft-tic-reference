# GUIComponentList_IsItemInView

- **Address:** `0x14040C29C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool GUIComponentList_IsItemInView(GUIComponentList *list, int item)`
- **Callers:** UIListGadget_SetCursor, UIListGadget_RestoreFocus and others
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether an item's whole cell lies inside the list's view at the current scroll.

## Behavior

- V: the cell (item % columns x width +688, item / columns x height +692, less the scroll +676 / +680) must start at or after 0 and end within the view's width +696 and height +700.

## Notes

Name is ours (was sub_14040C29C). An item can be bound to a slot (GUIComponentList_ItemToSlot) without being in view: the slots cover a little more than the view.

## Open questions

None recorded.
