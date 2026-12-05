# BattleDialog_SetSecondDialog

- **Address:** `0x14013FFFC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleDialog_SetSecondDialog(void *owner)`
- **Callers:** sub_1400EE3E0, sub_1400EEA50, sub_1400EEC18, sub_1400EEF8C, sub_1400EF5DC
- **Callees:** ConfirmWindow_SetDialog, UITable_GetRow, sub_14028F754

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads UIDialog row 100 into the battle dialog's second confirm window.

## Behavior

- V: the battle dialog is read at owner +160; nothing happens when it is null.
- V: ConfirmWindow_SetDialog(dialog +504, 100, 1); with row 100 of table 34, its message text id (+0x4) goes into the second text area (+1448, text id +1544), which is refreshed.
- V: +1904 = 0; no option count is copied.

## State touched

- Calls: [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [UITable_GetRow](UITable_GetRow.md)
- Writes: [UIAddonFFTOBattleDialog](../structs/UIAddonFFTOBattleDialog.md)

## Referenced by

- Called by: [sub_1400EEC18](sub_1400EEC18.md)

## Open questions

None recorded.
