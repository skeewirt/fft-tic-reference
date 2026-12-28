# PoachersDen_TopOnState

- **Address:** `0x1401B07EC`
- **Area:** [Items and shops](../areas/items.md)
- **Prototype:** `void PoachersDen_TopOnState(__int64 top, int state, __int64 a3)`
- **Callers:** a table pointer; no direct call
- **Callees:** GUITextNode_SetTextById, FacilityTop_ShowHelpText, MenuButtonLeft_SetFocus, GUINode_PlayShowHide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the title tab and the help line of the Poachers' Den for a new state.

## Behavior

- V: state 14: tab 1, text 2080. State 15: tab 2, text 2081, help 2140. State 16: help 2141. State 18: tab text 2082, help 2142. State 19: help 2143.

## State touched

- Calls: [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [FacilityTop_ShowHelpText](FacilityTop_ShowHelpText.md), [MenuButtonLeft_SetFocus](MenuButtonLeft_SetFocus.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md)

## Notes

Was sub_1401B07EC.

## Open questions

? the meaning of the third argument.
