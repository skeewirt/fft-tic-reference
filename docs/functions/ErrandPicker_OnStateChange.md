# ErrandPicker_OnStateChange

- **Address:** `0x1401A2FC8`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandPicker_OnStateChange(void *page, int state, int from)`
- **Callers:** TavernScreen_SetState (through the page's table)
- **Callees:** ConfirmWindow_SetDialog, ConfirmWindow_ShowHide, Errand_GetDispatchableRecord, GUICore_FocusNode, GUINode_PlayShowHide, sub_140131B30, sub_1401D1E30, sub_1401D1EAC, sub_1402AE9B8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The errand's unit picker page answers a new state of the tavern screen: the grid, the days, the confirm windows.

## Behavior

- V: slot 26 (+208) of the page's table 0x14070C568, called by TavernScreen_SetState for every page.
- V: state 6 on a hidden page empties the three picked units (+2864, -1 each) and their count (byte +2880), then counts the party records that can go (Errand_GetDispatchableRecord for 0 to 49) into +2876.
- V: state 7 opens the choice of days, 8 the confirm window with dialog 31, 9 closes it for the leaving, 10 and 11 the dialogs 32 and 38.
- V: only states 4 and 16 hide the page; leaving state 6 for another one leaves it drawn (seen live 2026-12-28).

## State touched

- Calls: [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [ConfirmWindow_ShowHide](ConfirmWindow_ShowHide.md), [Errand_GetDispatchableRecord](Errand_GetDispatchableRecord.md), [GUICore_FocusNode](GUICore_FocusNode.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [sub_1401D1E30](sub_1401D1E30.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Notes

Was sub_1401A2FC8.

## Open questions

None recorded.
