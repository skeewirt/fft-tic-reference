# BattleMenuList

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 904 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The list a battle command opens (its abilities, items or other entries), built into the static block that g_ListObjectPtr and g_ListAlias point at (0x1418716A0, the address the AI code uses as its current-action scratch): parallel arrays of 82 entries, 80 of them used, each byte array closed by a terminator byte. Built by BattleMenu_BuildCommandList (and its clear-only twin BattleMenu_ClearCommandList) in the Enhanced version; read by the menu's drawing, cursor and confirm code.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="cells"></a>`0x0` | cells | `uint16[82]` | V | The entries: the id with the tag 0x7000 (an ability) or 0x3800 (an item); 0xFFFF ends the list. Read by index (the cursor) by sub_14022EFF4, Battle_TimelineBuildList, Battle_TimelineRefresh, BattleMenu_RunCommandPicker and sub_140237FA4 (which guards the index below 0x52). |
| <a id="column2"></a>`0xA4` | column2 | `uint16[82]` | V | A second number per entry: from the bytes at +738, from +492, or the held count g_InventoryCounts[id] for item lists. |
| <a id="column3"></a>`0x148` | column3 | `uint16[82]` | V | A third number per entry, from the bytes at +738. |
| <a id="bytes_a"></a>`0x1EC` | bytes_a | `uint8[82]` | V | The usable-ability list's first byte list (the list builders write it through a pointer); compared with the unit's MP by BattleMenu_ConfirmListEntry. Terminator +572. |
| <a id="bytes_b"></a>`0x23E` | bytes_b | `uint8[82]` | V | Second byte list (cleared to 1); copied to +820 for kind-0 lists. Terminator +654. |
| <a id="flags"></a>`0x290` | flags | `uint8[82]` | V | Entry flags (cleared to 0; bits 0 and 1 tested by the readers); sub_14030EC48 writes it for kind-6 lists. Terminator +736. |
| <a id="bytes_d"></a>`0x2E2` | bytes_d | `uint8[82]` | V | Cleared to 1; the source of column2 / column3. Terminator +818. |
| <a id="bytes_e"></a>`0x334` | bytes_e | `uint8[82]` | V | Cleared to 0xFF; filled by an 80-byte copy of +574 (kind 0) or +492 (kind 0xA); read as 'nonzero and not 0xFF' by the drawing code. Terminator +900. |

## Behavior

- V: the builder clears 80 entries of every array (a loop of 80 with a range check at 0xA0 bytes), copies 80 bytes with five 16-byte moves, and counts the list with a loop that stops at 64 entries (command kinds whose word_140809922 entry is not 1) or at the terminator byte of +492 (kind 1, at most 80); only the counted entries get their tag.
- V (seen live 2026-12-06): a command list with more usable entries than that showed 64 entries (the last, entry 63, Ifrit); the entries written past 63 stayed in the block untagged.
- V: the byte lists are read at fixed offsets from a g_ListAlias load in five functions: sub_14022F4A4 (+656 and +820), sub_14022F868 (+656 and +820), BattleMenu_ConfirmListEntry (+656, +492, +820), and in the twin family BattleCommand_BuildScreen (+656, +820) and BattleMenuB_ConfirmListEntry (+656, +492, +820); sub_140237FA4 reads a cell only for an index below 0x52; the drawing code and the list loops read the cells and the flag words only through the pointers of g_BattleMenuListBlock.
- V: the flag words g_BattleMenuListFlags are named by three pointers of g_BattleMenuListBlock (+0x28 / +0x30 / +0x38) and by the same three of each of four 0x50-byte blocks of the event text at 0x140783000, 0x140783050, 0x1407830A0 and 0x1407830F0: the event text and the menu share them.
- V: the command kinds that build a list: 0 (a set's usable abilities), 1 (Items), 2 (Throw), 3 (Arithmeticks), 6 (the sets 176 and up in g_CommandKind), 7 (Iaido), 10 (Aim). Seen live 2026-12-06: Jump (set 18) opens no list (targeting at once), and set 176 as a party unit's secondary command opened none.
- V (seen live 2026-12-06): a kind-6 set as the unit's own command (+0x12 = 176) is its Abilities list itself, with no Attack row: Choco Beak and Choco Cure (cells 0x7109 / 0x710D, tag 0x7000), two of the set's first three slots.
- V (seen live 2026-12-06): Throw with no throwable held opens a list of one row drawn as a dash: the empty list (one cell 0x7000, count word 0, flag word 4, panel +0x140 = 0, a single visible row).
- V: six rows are visible (word_1407831B0 = min(count, 6), word_1407831B2 = count - 6); the menu block at 0x1407831C0 / C8 / D0 holds pointers to cells, column2 and column3, which the drawing code reads through its panel descriptor.
- V: a parallel flag word array of 80 words per builder family: word_140D492D0 (the Enhanced builder; word_140D49370 follows it) and word_141853C40 (the twin builder BattleMenuB_BuildCommandList, not run in Enhanced; 0x141853C40 + 0xA0 is the battle unit table).
- V: the same static block is used outside the menu: the AI's current action and its other scratch at fixed offsets (+0x00 onwards, +0x114, +0x170, +0x3B4, +0x5F4, +0xA74, +0xB4C, read directly), sub_14022F868's work area at +904..+2040, the event code's region from +2040 (two 21-byte arrays at +2964 and +2985, a word at +3048); the battle capture copies 0x19D0 bytes of it.
- V: BattleMenuB_BuildCommandList / BattleMenuB_ClearCommandList are twins of the builder and its clear with their own globals (menu block 0x14078DD50.., flag array word_141853C40, panel qword_14184B230); traced in an Enhanced battle, only the 0x140236... family ran.

## Notes

The functions named here have their own sheets.

## Open questions

? that the panel descriptor the drawing code reads (`*(panel + 64)`) is the block at 0x1407831B0 (inferred from offsets); ? the bounds inside the list builders that write through pointers into it.
