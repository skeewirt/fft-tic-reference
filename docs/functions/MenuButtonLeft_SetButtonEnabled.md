# MenuButtonLeft_SetButtonEnabled

- **Address:** `0x1402ABCE4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_SetButtonEnabled(UIGadgetFFTOMenuButtonLeft *g, int index, bool enable, bool skip)`
- **Callers:** BarTop_Setup, sub_140125414
- **Callees:** GUIComponent_Enable, GUIComponent_Disable, UIName_Key, GUINode_StopState, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Enables or greys out one left menu button.

## Behavior

- V: index 0..2 with a node and skip = 0 only.
- V: a node whose component kind (+536) is 5 is enabled or disabled as a component (GUIComponent_Enable / GUIComponent_Disable).
- V: enable stops 'Disable' and plays 'Enable'; disable stops 'Enable' and plays 'Disable'.

## State touched

- Calls: [GUIComponent_Enable](GUIComponent_Enable.md), [GUIComponent_Disable](GUIComponent_Disable.md), [UIName_Key](UIName_Key.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)
- Reads: [MenuButtonSlot](../structs/MenuButtonSlot.md)

## Referenced by

- Called by: [BarTop_Setup](BarTop_Setup.md)

## Notes

BarTop_Setup calls it with (1, 0, 0) to grey the tavern's errand button until situation 3220 holds.

## Open questions

None recorded.
