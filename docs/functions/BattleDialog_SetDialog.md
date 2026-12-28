# BattleDialog_SetDialog

- **Address:** `0x14014D4CC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int BattleDialog_SetDialog(UIAddonFFTOBattleDialog *dlg, int dialog_row)`
- **Callers:** EventPanel_ShowWaitTask, BattleMsg_AskYesNo, sub_1400E6E98, sub_1400E70AC, sub_1400E7358, sub_1400E760C, sub_1400EE640, sub_1400EEC18, sub_1400EF12C, sub_1400EF5DC, sub_1400EF9EC, sub_1401F5CEC, sub_140206F90, sub_140209F40, sub_14020D29C
- **Callees:** ConfirmWindow_SetDialog, UITable_GetRow, sub_14028F754

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads a UIDialog row into the battle dialog's first confirm window and copies its message and option count.

## Behavior

- V: clears dialog +440 (the first window's dialog row field, window +376), then ConfirmWindow_SetDialog(dlg +64, row, 1).
- V: with the UIDialog row (table 34): the message text id (+0x4) goes into the first text area (+1344, text id +1440) and it is refreshed.
- V: +1904 = the number of non-zero option text columns among +0x8, +0xC and +0x10; the count is returned.
- I: clearing the row field first makes SetDialog load the row even when it is the one shown.

## State touched

- Calls: [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [UITable_GetRow](UITable_GetRow.md)
- Writes: [UIAddonFFTOBattleDialog](../structs/UIAddonFFTOBattleDialog.md)

## Referenced by

- Called by: [BattleMsg_AskYesNo](BattleMsg_AskYesNo.md), [Deployment_ConfirmPlacement](Deployment_ConfirmPlacement.md), [EventPanel_ShowWaitTask](EventPanel_ShowWaitTask.md), [sub_1400EEC18](sub_1400EEC18.md), [sub_140206F90](sub_140206F90.md)

## Notes

The callers pass the add-on found at +160 of the panel owner (*(qword_143CD9DA8 + 16) + 144); its constructor sub_14014CA6C sets the UIAddonFFTOBattleDialog vtable.

## Open questions

None recorded.
