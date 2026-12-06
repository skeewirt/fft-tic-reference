# BattleMenu_ClearCommandList

- **Address:** `0x1402366C0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleMenu_ClearCommandList(void)`
- **Callers:** Battle_CommandTask, sub_14020327C, sub_140203450, sub_14020A7F0, BattleMenu_RunCommandPicker
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears the battle menu list object g_ListAlias names, and its flag words, before a command menu is built.

## Behavior

- V: 80 entries of every array: the cells and the third column 0xFFFF, the second column 0, the byte lists at +492 0xFF, +574 1, +656 0, +738 1, +820 0xFF, and 80 words of g_BattleMenuListFlags 0; then the terminator 0xFF at +572, +654, +736, +818 and +900.
- V: the loop has a range check at 0xA0 bytes (80 words) that ends in the compiler's range-check failure.

## State touched

- Writes: [g_ListAlias](../globals/g_ListAlias.md)

## Referenced by

- Called by: [BattleMenu_RunCommandPicker](BattleMenu_RunCommandPicker.md), [Battle_CommandTask](Battle_CommandTask.md), [sub_14020327C](sub_14020327C.md), [sub_140203450](sub_140203450.md)

## Notes

Name is ours (was sub_1402366C0). Its callers set g_ListAlias from g_ListObjectPtr first. The twin BattleMenuB_ClearCommandList clears word_141853C40 instead.

## Open questions

None recorded.
