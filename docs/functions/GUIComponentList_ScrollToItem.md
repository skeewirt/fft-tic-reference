# GUIComponentList_ScrollToItem

- **Address:** `0x14040C7D8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GUIComponentList_ScrollToItem(GUIComponentList *list, int item, char animate)`
- **Callers:** UIListGadget_SetCursor, UIListGadget_RestoreFocus and others
- **Callees:** GUIComponentList_SetScrollX, GUIComponentList_SetScrollY

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Scrolls a component list the least amount that brings an item fully into view.

## Behavior

- V: from the item's column (item % columns, +652) and line (item / columns) and the cell size (+688 / +692) it clamps the scroll offsets (+676 / +680) to the range that shows the cell in the view (+696 / +700) and sets them with GUIComponentList_SetScrollX / SetScrollY (animate as their third argument).

## State touched

- Calls: [GUIComponentList_SetScrollX](GUIComponentList_SetScrollX.md), [GUIComponentList_SetScrollY](GUIComponentList_SetScrollY.md)

## Referenced by

- Called by: [WorldMapBaseList_SelectTab](WorldMapBaseList_SelectTab.md)

## Notes

Name is ours (was sub_14040C7D8). Slots are re-bound later by GUIComponentList_LayoutSlots, which posts the list's events.

## Open questions

None recorded.
