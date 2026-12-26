# TurnPanel_RefreshUnit

- **Address:** `0x140216C78`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TurnPanel_RefreshUnit(int slot)`
- **Callers:** sub_140210AF0, sub_140214A70 (2 sites)
- **Callees:** BattleAct_GetActorObject, sub_1402607C0, TurnPanel_SetUnitPanel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one battle unit's tag on the field again (its place in the turn order, a pending action, its HP and statuses) when the unit is marked for it.

## Behavior

- V: does nothing unless the slot's bit in g_TurnPanelRefreshMask is set. With no acting unit's drawing object (BattleAct_GetActorObject) it clears the bit and returns.
- V: looks in g_TurnList (40 entries) for the unit's first entry, and for its first pending action that is not a jump (flags & 0x60 = 0x40).
- V: with an entry: TurnPanel_SetUnitPanel(slot of the entry, place, slot, flags, ability). The flags and the ability are those of the pending action when the acting unit is the unit itself and g_BattleState is 23 or 25; else the action's flag is taken off.
- V: a crystal, a chest and a unit with +0x61 bit 0x04 (Jumping) get the panel's 'nothing' form (-1 for the place).
- V: without an entry the call passes the slot itself as the entry's flags.
- V: the unit's bit is cleared only when TurnPanel_SetUnitPanel answered 0; while it answers 1 the tag is filled again on the next frame, which is how an HP bar runs down.

## State touched

- Calls: [BattleAct_GetActorObject](BattleAct_GetActorObject.md), [TurnPanel_SetUnitPanel](TurnPanel_SetUnitPanel.md)
- Reads: [g_TurnPanelRefreshMask](../globals/g_TurnPanelRefreshMask.md), [g_TurnList](../globals/g_TurnList.md), [g_BattleState](../globals/g_BattleState.md), [g_BattleUnitTable](../globals/g_BattleUnitTable.md)
- Writes: [g_TurnPanelRefreshMask](../globals/g_TurnPanelRefreshMask.md)

## Referenced by

- Observed behaviours: [TurnOrderListsAreCopiedNotShared](../behaviors/TurnOrderListsAreCopiedNotShared.md)

## Notes

Source: exe code read 2026-12-26. 541 bytes, read whole.

## Open questions

None recorded.
