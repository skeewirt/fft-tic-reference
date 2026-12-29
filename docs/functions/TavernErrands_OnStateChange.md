# TavernErrands_OnStateChange

- **Address:** `0x1401A1848`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TavernErrands_OnStateChange(void *page, int state, int from)`
- **Callers:** TavernScreen_SetState (through the page's table)
- **Callees:** CharaRender_SetSlotRequest, SpriteRecord_SetPaletteBits, UIListGadget_RestoreFocus, UIListGadget_SetCursor, UIListGadget_Show, sub_1400F144C, sub_140131B30, sub_14019F100, sub_14019F160, sub_1401A1FDC, sub_1401D1E30, sub_1401D1EAC, sub_14028D32C, sub_14028F320

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The tavern's errand list answers a new state of the screen: it shows, hides or goes behind a dialog.

## Behavior

- V: slot 26 (+208) of the page's table 0x14070C6B0, called by TavernScreen_SetState for every page.
- V: state 4 shows it (the list starts anew when it comes from state 1) and puts the hand on the row kept at +1848, or gives the list its focus back when that is -1; with no errand on it the footer row 5027 is asked for.
- V: states 6 and 12 hide it and put its list away; state 1 does the same and empties the entries (+1000..+1008, 344 bytes each).
- V: states 10 and 11 change the colour bits of the up to three unit figures at +1736 (32 bytes each).

## State touched

- Calls: [CharaRender_SetSlotRequest](CharaRender_SetSlotRequest.md), [SpriteRecord_SetPaletteBits](SpriteRecord_SetPaletteBits.md), [UIListGadget_RestoreFocus](UIListGadget_RestoreFocus.md), [UIListGadget_SetCursor](UIListGadget_SetCursor.md), [UIListGadget_Show](UIListGadget_Show.md), [sub_1401D1E30](sub_1401D1E30.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Notes

Was sub_1401A1848.

## Open questions

None recorded.
