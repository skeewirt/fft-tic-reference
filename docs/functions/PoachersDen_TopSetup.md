# PoachersDen_TopSetup

- **Address:** `0x1401B061C`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachersDen_TopSetup(__int64 top)`
- **Callers:** a table pointer; no direct call
- **Callees:** FacilityTop_BindNodes, ConfirmWindow_SetDialog, GUINode_FindDescendant, GUINode_FindPartByName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the top part of the Poachers' Den screen.

## Behavior

- V: FacilityTop_BindNodes(top +72, top, node "PoachersDenTop", 5, 29); title text 2080; ConfirmWindow_SetDialog(top +712, 50, 0).

## State touched

- Calls: [FacilityTop_BindNodes](FacilityTop_BindNodes.md), [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md)

## Notes

Was sub_1401B061C.

## Open questions

None recorded.
