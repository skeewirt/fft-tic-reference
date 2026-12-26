# UnitTags_ResetAll

- **Address:** `0x140106C54`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitTags_ResetAll(void *window)`
- **Callers:** BUi_BattleMenuWindowsReset, UIAddonFFTOBattleMain4_vfunc_4
- **Callees:** TurnPanel_FillUnitEntry, sub_14010C624, sub_1400F5860, sub_1400F6148, sub_14010819C, sub_1401072D8, sub_1401073C8, sub_14010E028, sub_14010E0CC, GUINode_SetScale, GUINode_StopState, GUINode_PlayStateAtFrame, GUINode_ApplyStateAtFrame, GUINode_FindState, GUINode_PlayState, GUIComponent_StopAllStates, GUIWidget_FindFirstKind1Component2

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the battle's main window back to its empty state, the tags of all 21 units with it.

## Behavior

- V: does nothing when the window has no first component.
- V: clears 11 records of 448 bytes from window +0x8250.
- V: for the units 0..20: empties the UnitTagEntry (look, HP share and KO count -1, texts and lists empty), calls TurnPanel_FillUnitEntry with nothing to show and sub_14010C624 to draw all of it, then copies the entry (448 bytes) to the entries of the frame before (+0xBA50).
- V: stops and restarts the states of the window's other parts and sets its counters back (the rest of the body).

## State touched

- Calls: [TurnPanel_FillUnitEntry](TurnPanel_FillUnitEntry.md), [sub_1400F6148](sub_1400F6148.md), [GUINode_SetScale](GUINode_SetScale.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_ApplyStateAtFrame](GUINode_ApplyStateAtFrame.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md)
- Writes: [UnitTagEntry](../structs/UnitTagEntry.md)

## Notes

Source: exe code read 2026-12-26. 1,344 bytes; the part for the units read closely, the rest only followed. The entries of the frame before are reached from the entry's own address (+0x24C0).

## Open questions

? what the 11 records from +0x8250 are.
