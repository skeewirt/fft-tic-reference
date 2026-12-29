# TavernRumours_OnStateChange

- **Address:** `0x1401A0338`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TavernRumours_OnStateChange(void *page, int state)`
- **Callers:** TavernScreen_SetState (through the page's table)
- **Callees:** GUICore_FocusNode, UIListGadget_RestoreFocus, sub_14019F100, sub_14019F160, sub_1401D1E30, sub_1401D1EAC, sub_14028D32C, sub_14028F320

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The tavern's rumour page answers a new state of the screen: it shows, hides or loses the focus.

## Behavior

- V: slot 26 (+208) of the page's table 0x14070C818, called by TavernScreen_SetState for every page.
- V: state 2 on a hidden page shows it and starts its list with the number of its entries (vector +1000..+1008, 16 bytes each); on a page that is shown already the list gets its focus back.
- V: state 1 hides a shown page, puts its list away (sub_14028D32C on the list at +96) and empties the entries.
- V: state 3 takes the focus from it. Every other state changes nothing: over the unit picker (state 6) a shown rumour page stays drawn, since the game never goes there from the rumours (seen live 2026-12-28).

## State touched

- Calls: [GUICore_FocusNode](GUICore_FocusNode.md), [UIListGadget_RestoreFocus](UIListGadget_RestoreFocus.md), [sub_1401D1E30](sub_1401D1E30.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Notes

Was sub_1401A0338.

## Open questions

None recorded.
