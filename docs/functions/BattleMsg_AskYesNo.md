# BattleMsg_AskYesNo

- **Address:** `0x1400E6C44`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char BattleMsg_AskYesNo(int *manager, unsigned int mode, __int64 a3, int *kind)`
- **Callers:** a table pointer (BattleMsg_InitHandlerTable); no direct call
- **Callees:** BattleDialog_Place, BattleDialog_SetDialog, BattleMsg_FillArgs, BattleDialog_SetMessage, BattleDialog_Show, sub_1401351A0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Asks a battle message as a Yes / No question in the battle dialog.

## Behavior

- V: the message is in the manager's dwords 3403..3405: kind, group, number. With all three 0 another agent (+96) is asked instead and *kind becomes 3.
- V: mode 0 or 1 (open): the dialog gets UIDialog row 101, or 103 for the message {2, 2, 23}; its text is the message's (BattleMsg_FillArgs, BattleDialog_SetMessage) and *kind becomes 4. Then BattleDialog_Show(mode).
- V: returns 0 when the agent it needs is not ready, else 1.

## State touched

- Calls: [BattleDialog_Place](BattleDialog_Place.md), [BattleDialog_SetDialog](BattleDialog_SetDialog.md), [BattleMsg_FillArgs](BattleMsg_FillArgs.md), [BattleDialog_SetMessage](BattleDialog_SetMessage.md), [BattleDialog_Show](BattleDialog_Show.md)

## Notes

Name is ours (was sub_1400E6C44).

## Open questions

None recorded.
