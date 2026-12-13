# BattleMenu_BuildCommandList

- **Address:** `0x14023678C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleMenu_BuildCommandList(int mode)`
- **Callers:** BattleMenu_RunCommandPicker
- **Callees:** Unit_ListLearnedSetAbilities, Unit_ListItemCommandItems, Unit_ListThrowableItems, sub_14030E94C, Unit_ListArithmeticksSpells, sub_14030EC48, Unit_ListIaidoItems, Unit_ListAimAbilities

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list a battle command opens (a set's abilities, the Items, Throw, Iaido or Aim list, the Arithmeticks queries and spells) into the battle menu list object, with each entry's numbers and greying, and lays out the list window.

## Behavior

- V: the object is the one g_ListAlias names; the menu block g_BattleMenuListBlock (0x1407831B0) gets the pointers to its three word columns at +0x10 / +0x18 / +0x20 (stores to qword_1407831C0 / C8 / D0). The acting unit is the high word of dword_1407DCF98 (a slot of g_BattleUnitTable up to 20); the command is the row g_BattleMenuBlock +0x1B0: its set byte from g_BattleCommandBytes and its kind from g_BattleCommandKinds. The mode argument, the set and the kind are kept in dword_140D4054C, the byte at 0x142FD35A5 and dword_140D4055C.
- V: it clears the object first (80 entries of each array: cells and the third column 0xFFFF, the second column 0, byte lists +492 0xFF, +574 1, +656 0, +738 1, +820 0xFF; the flag words of g_BattleMenuListFlags 0; a terminator 0xFF after each byte list), the same clear as BattleMenu_ClearCommandList.
- V: by command kind: 0 = the usable-ability list Unit_ListLearnedSetAbilities(unit, set, cells, +492, +574, -, +656, +738), then +574 copied to +820 (80 bytes); 1 = Unit_ListItemCommandItems, 2 = Unit_ListThrowableItems, 7 = Unit_ListIaidoItems (item byte lists into +492); 3 = Arithmeticks: mode 0 Unit_ListArithmeticksSpells into the cells, modes 1 / 2 the queries (sub_14030E94C with the mask 0x0F / 0xF0); 6 = sub_14030EC48 (cells and the +656 bytes); 10 = Unit_ListAimAbilities (cells, +492, +738), then +492 copied to +820. Any other kind lists nothing.
- V: a byte-list kind (word_140809922[4 x kind] = 1: Items, Throw, Iaido) copies the +492 bytes up to 0xFF into the cells (at most 80), the +738 bytes into the third column and the held count g_InventoryCounts[id] into the second; an entry held 0 gets flag word 4. Any other kind counts the cells up to 0xFFFF, at most 64: entries past 64 are neither counted nor tagged.
- V: each counted cell gets its tag (0x3800 item, 0x7000 ability). Kind 0: flag word 8 when the unit's MP (unit +0x34) is below the entry's +492 cost and +820 is nonzero (or the set is 0x45, always). Kinds 0 and 6: flag word 8 when the entry's +656 bit 1 is set, +820 is nonzero and the unit is Silenced (unit +0x62 bit 0x08).
- V: the layout: the menu block's words +6 / +8 start at 0x6A / 0x7E (one dword store of 0x7E006A) and lose 4 (one number column) or 8 (the cost column, kind 0 with a nonzero cost), +0xA = 0x30000, +0xC = 0x20002 on the Arithmeticks query lists (one dword store, so +0xE = 2 there too), +0xE = 3 (a list with held counts or the cost column) or 2; g_BattleMenuBlock +0x10C / +0x114 / +0x11C = 0xA8 (held counts), 0xA4 (costs), 0x94 or 0x88 (queries), +0x140 = 5..9, +0x15A = 5 (abilities), 0x11 (items) or 0x17 (Iaido; formed as 0x11 + 6).
- V: an empty list gets one entry: cell 0x7000 with flag word 4 (+0x140 = 0). Rows shown: the block's word +0 = min(count, 6), +2 = count - 6 (0 when fewer); with fewer than 6 rows g_BattleMenuBlock +0x112 = 0x30 + 8 x (6 - count). Then the list's row record at qword_140D40AA8 + 0x800 x dword_140D40948 (a shift by 11) is set to 1, 0, 1.
- V (seen live 2026-12-06): a set of 300 learned entries listed 64 (the last entry 63); Items, Aim, Iaido, Throw and the three Arithmeticks lists of one unit were listed with the numbers and greying above.
- V: the per-entry greying ends at 0x140236E3E (twin BattleMenuB_BuildCommandList: its own address 0x1402EAC3E): r11 walks the flag words, the entry's cell is at the same index of the list object.

## State touched

- Calls: [Unit_ListLearnedSetAbilities](Unit_ListLearnedSetAbilities.md), [Unit_ListItemCommandItems](Unit_ListItemCommandItems.md), [Unit_ListThrowableItems](Unit_ListThrowableItems.md), [sub_14030E94C](sub_14030E94C.md), [Unit_ListArithmeticksSpells](Unit_ListArithmeticksSpells.md), [sub_14030EC48](sub_14030EC48.md), [Unit_ListIaidoItems](Unit_ListIaidoItems.md), [Unit_ListAimAbilities](Unit_ListAimAbilities.md)

## Referenced by

- Called by: [BattleMenu_RunCommandPicker](BattleMenu_RunCommandPicker.md)
- Observed behaviours: [AbilityRefusalBanners](../behaviors/AbilityRefusalBanners.md), [BattleAbilityListBuffersHold20Words](../behaviors/BattleAbilityListBuffersHold20Words.md)

## Notes

Name is ours (was sub_14023678C). The twin BattleMenuB_BuildCommandList holds the same code over its own globals. The object, its arrays and its readers: struct BattleMenuList.

## Open questions

None recorded.
