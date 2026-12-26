# TurnPanel_ResetRows

- **Address:** `0x140216C04`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TurnPanel_ResetRows(void)`
- **Callers:** sub_1401F014C, sub_140210AF0
- **Callees:** TurnPanel_SetUnitPanel

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes down the turn list's display: 21 rows are emptied and nothing is left marked for a refresh.

## Behavior

- V: sets g_TurnPanelRefreshMask to 0 and two fields of the battle's main window (+0x102B0 = 0, +0x102B4 = 2).
- V: for the rows 0..20 calls TurnPanel_SetUnitPanel(row, -1, -1, row, 0) and writes 0xFF into the first byte of the g_TurnList entry of the same number.
- V: g_TurnList has 40 entries; the entries from 21 on keep what they held.

## State touched

- Calls: [TurnPanel_SetUnitPanel](TurnPanel_SetUnitPanel.md)
- Writes: [g_TurnPanelRefreshMask](../globals/g_TurnPanelRefreshMask.md), [g_TurnList](../globals/g_TurnList.md)

## Referenced by

- Observed behaviours: [TurnOrderListsAreCopiedNotShared](../behaviors/TurnOrderListsAreCopiedNotShared.md)

## Notes

Source: exe code read 2026-12-26. 114 bytes, read whole.

## Open questions

None recorded.
