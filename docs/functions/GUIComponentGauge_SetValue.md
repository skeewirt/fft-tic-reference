# GUIComponentGauge_SetValue

- **Address:** `0x14040DC90`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 GUIComponentGauge_SetValue(GUIComponentGauge *g, int value, unsigned char atOnce)`
- **Callers:** UnitInfoPanel_Fill, TurnRow_Refresh, sub_14010C088, sub_14011E7A0, sub_14029366C, sub_1403F2BD4
- **Callees:** GUINode_FindState, GUINode_PlayStateAtFrame, sub_14040E1B8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives a gauge its value, with the movement of a gain or a loss or at once.

## Behavior

- V: the value is held between the gauge's minimum (+656) and maximum (+660); the present one (+648) is kept at +652 first.
- V: a lower value stops the state Increase (name table +4856) and plays Decrease (+4872); a higher one does the reverse; the same value with atOnce puts both on their last frame.
- V: atOnce: the three displayed fractions (+668, +676, +684) become (value - minimum) / (maximum - minimum) and are drawn (sub_14040E1B8). Otherwise the three are copied to +664, +672 and +680, where the movement starts, and +688 is set: GUIComponentGauge_Step does the rest.
- V: a maximum equal to the minimum divides by zero, which is why the unit panel writes a maximum of at least 1.

## State touched

- Calls: [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md)

## Referenced by

- Called by: [TurnRow_Refresh](TurnRow_Refresh.md), [UnitInfoPanel_Fill](UnitInfoPanel_Fill.md)

## Open questions

None recorded.
