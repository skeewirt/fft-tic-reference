# TabRow_OnInput

- **Address:** `0x1402A8A84`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool TabRow_OnInput(TabRowGadget *g, TabInputResult *out)`
- **Callers:** sub_1402A34C4
- **Callees:** Input_IsActionHeld, Input_IsActionMapped, sub_1400F0D98, TabRow_SelectTab, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the selected tab with the previous / next tab actions (39 / 40).

## Behavior

- V: no input while the pause manager's current state byte is 2 or 9, or when the row has one tab or none (+928).
- V: both actions held at once do nothing; action 39 steps -1 and action 40 steps +1.
- V: the step wraps around when Input_IsActionMapped reports the action and clamps to the ends when only sub_1400F0D98 does.
- I: a fresh press wraps and an auto-repeat stops at the end (sub_1400F0D98 taken as the repeat test).
- V: when byte +912 is set and the forced index +904 differs from the current tab, the forced index is used instead.
- V: on a change: TabRow_SelectTab, out[0] = the new index, byte out+8 = 1, out[1] = the selected index; the 'Down' state plays on the pressed button's node (PushLeft at +432, PushRight at +616); returns 1. With no change out[1] = the current index and it returns 0.

## State touched

- Calls: [Input_IsActionHeld](Input_IsActionHeld.md), [TabRow_SelectTab](TabRow_SelectTab.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)
- Reads: [TabRowGadget](../structs/TabRowGadget.md)

## Open questions

None recorded.
