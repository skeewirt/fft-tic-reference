# BattleDialog_Show

- **Address:** `0x140140078`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleDialog_Show(void *owner, int mode)`
- **Callers:** Deployment_ConfirmPlacement, Deployment_StepState, EventPanel_ShowWaitTask, SceneMsgTask_Run, sub_140206F90, sub_140209F40, sub_1400EE640 and others
- **Callees:** ConfirmWindow_ShowHide, UIGuide_Show, sub_1400EB79C, sub_1400FB3B0, sub_1400FB7C8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens or closes the battle dialog (the question window with up to three answers).

## Behavior

- V: the dialog add-on is at owner +160 (owner = *(*(qword_143CD9DA8 + 16) + 144)); nothing without it.
- V: mode 0 shows the window with its animation and mode 1 at once; mode -1 closes it with the animation and -2 at once (ConfirmWindow_ShowHide on add-on +64).
- V: modes 0 and -1 also set byte +416 of the node at add-on +944 (BattleDialog_IsOpen).
- V: opening hides the footer guide when it is up and remembers that at add-on +1908; closing shows it again.
- V: with an option count (+1904) it also shows the pointing hand at the focus (modes 0 and 1) or hides it (-1 and -2), through sub_1400FB3B0. Closing it therefore leaves the screen below without its hand until that screen shows it again (seen live 2026-12-27 over the tavern's rumour page).
- V (seen live 2026-12-26): the dialog also opens over the tavern screen.

## State touched

- Calls: [ConfirmWindow_ShowHide](ConfirmWindow_ShowHide.md), [UIGuide_Show](UIGuide_Show.md)

## Referenced by

- Called by: [BattleMsg_AskYesNo](BattleMsg_AskYesNo.md), [Battle_StateConfirmAction](Battle_StateConfirmAction.md)

## Notes

Was sub_140140078.

## Open questions

None recorded.
