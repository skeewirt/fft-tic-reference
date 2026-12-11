# Unit_ListBattleCommands

- **Address:** `0x14030E010`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Unit_ListBattleCommands(unsigned int slot, uint8_t *out)`
- **Callers:** BattleCommand_BuildUnitList, BattleMenu_BuildAbilityCommands
- **Callees:** sub_14030DB88, Unit_CommandHasUsable

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the commands a battle unit has under Abilities into a byte list ended by 0xFF: Attack, the job command, the second command and the commands its supports add; also fills g_BattleCommandKinds and the greyed flags.

## Behavior

- V: the unit is sub_14030DB88(slot). When its job command (+0x12) or its second command (+0x13) is in 0xB0..0xDF (set + 0x50 compared unsigned with 0x2F), the list is that one set alone (out[0] = the job command, kind from g_CommandKind), returns 1.
- V: otherwise, unless the unit cannot act (+0x65 bit 0x04, or +0x1B4 bit 0x40 while dword_14185670C is 0: out[0] = 0xFF), the list is 1 (Attack), the job command unless it is 0 or 0x18, the second command unless 0, set 2 (Evasive Stance) when the support byte +0x9B has 0x40, and set 3 (Reequip) when it has 0x20 (both only when +0x63 bit 0x02, Toad, is clear); 0xFF ends it, returns 0 (-1 when the unit lookup fails).
- V: the output pointer is advanced in place (the list is a byte stream); the callers pass g_BattleCommandBytes (0x140D40838, BattleMenu_BuildAbilityCommands) or g_BattleCommandBytesB (0x14184B2C0, BattleCommand_BuildUnitList); the pointer travels in rdx, so the open database shows only the slot.
- V (round c3): every other access to g_BattleCommandKinds (0x14184A9A8) is a read: BattleMenu_BuildCommandList, BattleMenu_RunCommandPicker, BattleMenu_BuildAbilityCommands, BattleMenu_ConfirmRow, BattleMenuB_BuildCommandList, BattleCommand_BuildMenu and BattleCommand_BuildUnitList. A row with a monster command keeps its kind unmasked and greyed flag 0, so it never reaches the screen code table of BattleMenu_ConfirmRow (BattleCommandKindScreenCodes).
- V: each listed command gets its kind (g_CommandKind[set] & 0x0F) in g_BattleCommandKinds and its greyed flag in g_BattleCommandGreyed (1 when Unit_CommandHasUsable(slot, set, kind, unit) answers 0); at most 6 entries.
- V: the list is complete before the kind loop starts (at 0x14030E0D5, +0xC5 into the function, the 0xFF end is written, then the loop reads the bytes back from the output), so the loop gives a kind and a greyed flag to whatever the bytes hold at that point.
- V: at 0x14030E0D5 the registers hold rsi = the start of the output (copied from rdx at 0x14030E047), r8 = the cell the 0xFF end goes to, ebp = the slot, r9 = the unit record; 0x14030E0D5 is reached only from the main path (its one jump comes from 0x14030E0CC), not from the monster-set path (0x14030E12E) or the cannot-act path (0x14030E128). The three instructions from 0x14030E0D5 to 0x14030E0E2 (edi cleared, the 0xFF end stored at r8, the address of g_BattleCommandKinds loaded into r14) have no jump landing inside them after their first byte.
- V (seen live 2026-12-09): the game's supports set one of the two bits, so a unit lists at most 4; with both bits written into a unit's +0x9B (0x60) it listed 5: Attack, Duel, Throw, Evasive Stance, Reequip.

## State touched

- Calls: [sub_14030DB88](sub_14030DB88.md), [Unit_CommandHasUsable](Unit_CommandHasUsable.md)
- Reads: [g_CommandKind](../globals/g_CommandKind.md)
- Writes: [g_BattleCommandBytes](../globals/g_BattleCommandBytes.md), [g_BattleCommandBytesB](../globals/g_BattleCommandBytesB.md), [g_BattleCommandKinds](../globals/g_BattleCommandKinds.md)

## Referenced by

- Called by: [BattleMenu_BuildAbilityCommands](BattleMenu_BuildAbilityCommands.md)
- Observed behaviours: [AiEvasiveStanceReadsTheSupportWord](../behaviors/AiEvasiveStanceReadsTheSupportWord.md), [BattleCommandMenuCarriesSetsAsBytes](../behaviors/BattleCommandMenuCarriesSetsAsBytes.md), [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md)

## Notes

Was sub_14030E010 (its hand-written sheet merged here). Geomancy (set 17) can only be the job command or the second command, so it is never past the third entry. The help card under the menu does not read this list: PreviewUnit_CommandCardKind decides a row's card from the unit's +0x12 / +0x13 alone.

## Open questions

None recorded.
