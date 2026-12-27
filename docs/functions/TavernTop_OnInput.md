# TavernTop_OnInput

- **Address:** `0x14019F498`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TavernTop_OnInput(void *page, int state, int *request)`
- **Callers:** sub_14019DF88 (vtable call)
- **Callees:** Input_TestAction, UIMenuFunction_OnInput, sub_1402AB47C, sub_1402AC7E0, sub_1402ACA1C, sub_1400FC794, sub_1400F4BCC, Input_ClearActionRows, Input_PauseFor, Shop_GetUiRowId, Guide_TryAutoShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Input of the tavern's top page: turns the button pressed into a request that Tavern_TopInput carries out.

## Behavior

- V: vtable slot 24 (+192) of UIAddonFFTOBarTop (vtable 0x14070C998); reached through sub_14019DF88 in states 1 and 5.
- V: while byte +704 is set it takes no request (it only shows guides).
- V: confirm (action 0x1A, or byte +504): with the cursor (+596) on button 1 the request is 4 (errands), or 5 when the pointer at +544 is null or its byte +554 is 0 (refused); on another button 2 (rumours). Sound 14 goes with 2 and 4.
- V: action 0x1B (tested in sub_1402AB47C) gives request 0 (leave).
- V: else a hovered button (+496) other than the cursor gets the focus (sub_1402AC7E0, sound 17), or UIMenuFunction_OnInput moves the cursor.
- V: in state 5 a press of action 0x1A, 0x15 or 0x1B (tested in sub_1400FC794) gives request 26 and starts a 0.5 s timer (+712, flag +716); when it has run out the request is 1 (back to the top).

## State touched

- Calls: [Input_TestAction](Input_TestAction.md), [UIMenuFunction_OnInput](UIMenuFunction_OnInput.md), [sub_1400F4BCC](sub_1400F4BCC.md), [Input_ClearActionRows](Input_ClearActionRows.md), [Input_PauseFor](Input_PauseFor.md), [Shop_GetUiRowId](Shop_GetUiRowId.md), [Guide_TryAutoShow](Guide_TryAutoShow.md)

## Notes

Was sub_14019F498.

## Open questions

None recorded.
