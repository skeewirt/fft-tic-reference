# TavernTop_OnStateChange

- **Address:** `0x14019F694`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TavernTop_OnStateChange(void *page, int newState, int oldState)`
- **Callers:** TavernScreen_SetState (vtable call)
- **Callees:** sub_1402AC964, sub_1402AC8E8, sub_1402AB9A8, sub_1402A91E4, sub_1402AC7E0, GUICore_FocusNode, MainTab_SelectTab, TavernTop_ShowSlotsLeft, GUINode_PlayShowHide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The tavern top page's answer to a new state of the screen: its caption, focus and background.

## Behavior

- V: vtable slot 26 (+208) of UIAddonFFTOBarTop (vtable 0x14070C998).
- V: state 0 calls sub_1402AC964 on the facility header (+72).
- V: states 1, 2 and 4 hand the header UI texts 1840, 1841 and 1842 (sub_1402AC8E8); state 5 drops the focus; 6 reached from 4 selects tab 3 of the tab strip at +608 (MainTab_SelectTab).
- V: the node at +680 plays ShowBG / HideBG when the state enters or leaves 6..9, and ShowBlur / HideBlur as the state asks for the blurred background.

## State touched

- Calls: [sub_1402A91E4](sub_1402A91E4.md), [GUICore_FocusNode](GUICore_FocusNode.md), [MainTab_SelectTab](MainTab_SelectTab.md), [TavernTop_ShowSlotsLeft](TavernTop_ShowSlotsLeft.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md)

## Notes

Was sub_14019F694.

## Open questions

None recorded.
