# TavernScreen_SetState

- **Address:** `0x14019DCD4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TavernScreen_SetState(void *screen, int state)`
- **Callers:** TavernRumours_BuildList, Tavern_RumorsListInput, Errand_BuildBoard, Errand_BoardInput, ErrandUnitPick_Input, ErrandUnitPick_Open, Errand_ReportDialogueStep, Errand_ProfitEndStep, Tavern_TopInput
- **Callees:** UIGuide_Set, UIGuide_Show, ErrandPicker_SetGuide, sub_1400EBDCC, sub_1400EC488, sub_1400EC554, sub_1401D1EAC, sub_1401E30EC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the tavern screen to a new state: tells its pages, and sets the footer guide and the background for it.

## Behavior

- V: the state is the dword at screen +152; nothing happens when the new state equals it.
- V: every page in the vector at screen +80..+88 gets the new state at its +64 and a call of its vtable slot 26 (+208) with the new and the old state (the top page's is TavernTop_OnStateChange).
- V: the footer guide follows the state: row 5001 for state 1, 5010 for 2 and 3, 5024 for 7, 5030 for 11; for 6 it is 5027 or the row ErrandPicker_SetGuide picks from the units chosen so far.
- V: known states from the callers and the input dispatcher sub_14019DF88: 1 and 5 the top page (5: errands refused), 2 and 3 the rumour page, 4 the errand list, 6 to 11 the unit picker and its dialogs.
- V: the screen object is at *(*(qword_143CD9DA8 + 16) + 328).

## State touched

- Calls: [UIGuide_Set](UIGuide_Set.md), [UIGuide_Show](UIGuide_Show.md), [ErrandPicker_SetGuide](ErrandPicker_SetGuide.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Referenced by

- Called by: [ErrandUnitPick_Open](ErrandUnitPick_Open.md), [TavernLevelUp_Open](TavernLevelUp_Open.md)

## Notes

Was sub_14019DCD4. The screen's pages: +104 top, +112 rumours, +120 errand list, +128 dispatch, +136 confirm and result, +144.

## Open questions

? the states above 11; ? what the sound call made on entering state 6 starts.
