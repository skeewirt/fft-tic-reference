# BattleMenuSteps

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable (initialised data)
- **Address:** `0x140809960`
- **Rows:** 61 rows of 32 bytes
- **Keyed by:** step number
- **Read by:** [BattleMenu_RunStep](../functions/BattleMenu_RunStep.md), [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md)
- **Row layout:** [BattleMenuStepRecord](../structs/BattleMenuStepRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle command menu's steps: the menu id, window, screen code, auxiliary word and task each step sets and runs, and its alternate step. Verdict: code-table with data fields.

## Behavior

- V: BattleMenu_RunStep copies +0 to the current menu id, +2 to the window record (+4)'s +28, +6 to word_140782B2C, +8 to the window record's +32, and starts the task +16 in scene task slot 8
- V: while any of the bits 0x18000 of dword_140782A24 is set, the step at +24 runs instead
- V: BattleMsg_Dispatch rewrites the screen code of steps 29 and 50 at run time
- V (live 2026-12-05): read on every menu step in Enhanced
- V: the rows are the in-place table exe.battle.menu_steps

## Notes

Our names. Tags: V. Bytes +10..+15 and +26..+31 are read by no code.

## Open questions

? what each of the six stock step tasks shows.
