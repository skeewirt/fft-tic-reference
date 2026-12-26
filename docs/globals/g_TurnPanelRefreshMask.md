# g_TurnPanelRefreshMask

- **Kind:** global
- **Address:** `0x140D40590`
- **Type:** `battle ui`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Turn panel refresh mask, one bit per battle slot (32 bits): bit n = refill unit n's panel (sub_140216C78 calls TurnPanel_SetUnitPanel and clears the bit); -1 = all. Also written by Battle_Init, Battle_CommandTask, TurnPanel_HandleChangeDisplay, sub_140210AF0, sub_140216C04 (clear) and sub_14026A7B8 (single bits).

## Referenced by

- Observed behaviours: [TurnOrderListsAreCopiedNotShared](../behaviors/TurnOrderListsAreCopiedNotShared.md)
- Read by: [TurnPanel_RefreshUnit](../functions/TurnPanel_RefreshUnit.md)
- Written by: [TurnPanel_HandleChangeDisplay](../functions/TurnPanel_HandleChangeDisplay.md), [TurnPanel_RefreshUnit](../functions/TurnPanel_RefreshUnit.md), [TurnPanel_ResetRows](../functions/TurnPanel_ResetRows.md)

## Open questions

None recorded.
