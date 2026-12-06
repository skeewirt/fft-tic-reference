# BattleMenuB_ClearCommandList

- **Address:** `0x1402EA4C0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleMenuB_ClearCommandList(void)`
- **Callers:** BattleCommand_BuildMenu
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The twin of BattleMenu_ClearCommandList: the same clear with the flag words g_BattleMenuListFlagsB.

## Behavior

- V: the same 80-entry clear and terminators as BattleMenu_ClearCommandList over g_ListAlias; the flag words are word_141853C40 (80 words, which end where g_BattleUnitTable begins).

## Referenced by

- Called by: [BattleCommand_BuildMenu](BattleCommand_BuildMenu.md)

## Notes

Name is ours (was sub_1402EA4C0).

## Open questions

None recorded.
