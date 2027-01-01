# GUIComponentList_SetItemCount

- **Address:** `0x14040CA1C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 GUIComponentList_SetItemCount(GUIComponentList *list, int count)`
- **Callers:** sub_1400F56D8, sub_14028D7BC, sub_14028D870, sub_1403F2BD4
- **Callees:** GUIComponentList_MeasureCells

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the number of list items; when it changed, invalidates the bound slots and marks both the scroll bars and the layout dirty.

## Behavior

- V: when list+648 != count: list+672 = -1; list+648 = count; GUIComponentList_MeasureCells(list) takes the cell and view sizes from the layout again; word list+684 = 0x0101, i.e. +684 (scroll bars dirty) = 1 and +685 (layout dirty) = 1. Equal count does nothing.

## State touched

- Calls: [GUIComponentList_MeasureCells](GUIComponentList_MeasureCells.md)

## Notes

The name is ours (IDB: sub_14040CA1C). list+672 = -1 is the 'nothing bound / no cursor item' marker (I; not read elsewhere here).

## Open questions

? role of +672.
