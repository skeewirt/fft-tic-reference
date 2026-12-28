# PoachersDen_TopMenuStep

- **Address:** `0x1401B0A7C`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachersDen_TopMenuStep(__int64 *den, int state, unsigned int *result)`
- **Callers:** PoachersDen_RouteInput
- **Callees:** MenuButtonLeft_OnInput, Guide_TryAutoShow, FacilityTop_ShowHelpText, Shop_GetUiRowId, GUINode_PlayShowHide, sub_1401B0E64

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the top menu of the Poachers' Den and, on the first visit, runs its introduction.

## Behavior

- V: the answer of MenuButtonLeft_OnInput becomes the next state: 0 gives 15 (process), 1 gives 18 (sell), 100 gives 13 (leave).
- V: state 42 runs the steps of the introduction.

## State touched

- Calls: [MenuButtonLeft_OnInput](MenuButtonLeft_OnInput.md), [Guide_TryAutoShow](Guide_TryAutoShow.md), [FacilityTop_ShowHelpText](FacilityTop_ShowHelpText.md), [Shop_GetUiRowId](Shop_GetUiRowId.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md)

## Referenced by

- Called by: [PoachersDen_RouteInput](PoachersDen_RouteInput.md)

## Notes

Was sub_1401B0A7C.

## Open questions

None recorded.
