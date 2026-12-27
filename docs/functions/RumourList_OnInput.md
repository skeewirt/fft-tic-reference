# RumourList_OnInput

- **Address:** `0x1401A0100`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void RumourList_OnInput(void *page, int state, int *request)`
- **Callers:** sub_14019DF88 (vtable call)
- **Callees:** sub_14019EED4, sub_1400FC794, UIName_Key, GUINode_FindState, GUINode_PlayState, UIName_ReleaseKey, GUIComponentList_GetItemComponent, UIGadgetFFTOVScrollText_HandleScrollInput

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Input of the tavern's rumour page: the list, and the tavernmaster's talk window over it.

## Behavior

- V: vtable slot 24 (+192) of UIAddonFFTOBarGossipMain (vtable 0x14070C818); nothing while the page is not ready.
- V: state 2 with the timer at +1048 running: it counts down; when it runs out and the cursor (+192) is on an entry, the object at +16 is told the entry's id, the request is 3 and the node at +72 plays ShowTalkWindow.
- V: state 2 else: sub_14019EED4 (action 0x1B, tested in its callee sub_1402AB47C: request 1; else the list and the text scroll).
- V: action 0x1A there (in sub_14019EED4) only calls vtable slot 32 of the page, which plays sound 0x66 (that slot's own body): confirm does nothing on a rumour.
- V: state 3: a press (sub_1400FC794) gives request 2, plays HideTalkWindow, clears the entry's new mark and redraws its row.
- V: the entries are 16 bytes each in the vector at +1000..+1008: the id at +0, the new mark at byte +13.

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [GUIComponentList_GetItemComponent](GUIComponentList_GetItemComponent.md), [UIGadgetFFTOVScrollText_HandleScrollInput](UIGadgetFFTOVScrollText_HandleScrollInput.md)

## Notes

Was sub_1401A0100.

## Open questions

? what arms the timer at +1048.
