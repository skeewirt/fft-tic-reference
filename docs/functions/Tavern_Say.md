# Tavern_Say

- **Address:** `0x1402D541C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Tavern_Say(int textId, int voiceId)`
- **Callers:** Tavern_Open, Tavern_TopInput, TavernRumours_BuildList, Errand_BuildBoard, Errand_BoardInput, Errand_BoardConfirmInput, Errand_ConfirmDialogInput, Errand_SelectBoardEntry, Errand_Recall, Errand_ReportListInput, Errand_ReportDialogueStep, Errand_ProfitEndStep, ErrandUnitPick_Input, sub_140197760
- **Callees:** sub_1402D5454

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the tavernmaster's line, or puts it away.

## Behavior

- V: stores the text id (with a mode of 25, or 0 for -1) in the block off_14078D5D8 points at (+28672, +28680) and calls sub_1402D5454 with both arguments and the text id that was there before.
- V: text -1: the line is put away (sub_1401E3438 and, with the dword pair at +28816 set, the renderer manager's byte +12084).
- V: else it shows nothing while the tavern screen is not ready (its vtable slot 16). A voice id of 0 or less is taken from a fixed list by text id (47110 gives 101, 47111 gives 118); a text id not in that list then shows nothing.
- V: the line's voice is resolved (ShopVoice_Resolve) and the balloon started through sub_14021E7FC.

## Referenced by

- Called by: [Tavern_Open](Tavern_Open.md)

## Notes

Was sub_1402D541C. (-1, -1) is the call that puts the line away.

## Open questions

None recorded.
