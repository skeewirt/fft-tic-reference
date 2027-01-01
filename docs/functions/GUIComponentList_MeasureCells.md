# GUIComponentList_MeasureCells

- **Address:** `0x14040C604`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 GUIComponentList_MeasureCells(GUIComponentList *list)`
- **Callers:** GUIComponentList_SetItemCount, JobChangeAddon_OpenAbilityTab
- **Callees:** GUINode_FindPartByName, sub_14040C37C, UIName_Key, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes a list's cell size and view from its layout and works out how many row slots it needs.

## Behavior

- V: finds the part 'ListItem' among the list's own parts (list+272); without one it does nothing.
- V: cell size (+688 width, +692 height) = the part's size (+64, +68); view size (+696, +700) and origin (+704, +708) = size and position (+56) of the node the part hangs on (part+24). So a view written into the list lasts only until the number of items changes (seen live 2027-01-01: 720 written, 730 back after the next count).
- V: columns = min(+652, (width of the list +336 rounded up to cells) + 1), rows = (height +340 rounded up to cells) + 1; cell sizes below 1 become 1; slots bound = min(columns x rows, item count), made by sub_14040C37C; +656 / +660 / +664 = slots, columns, rows; +685 (layout dirty) = 1.

## State touched

- Calls: [GUINode_FindPartByName](GUINode_FindPartByName.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Referenced by

- Called by: [GUIComponentList_SetItemCount](GUIComponentList_SetItemCount.md)

## Notes

The name is ours (IDB: sub_14040C604).

## Open questions

None recorded.
