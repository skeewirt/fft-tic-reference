# CombatSet_Apply

- **Address:** `0x1403333F0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CombatSet_Apply(char set, char flag)`
- **Callers:** sub_140336F5C, sub_140337B84
- **Callees:** sub_1402888E8, JobCommand_SameGroup, PartyMenu_EquipAbilityWord, sub_1403331F8, PartyUnit_WriteBackToSave, JobScreen_RefreshAfterChange

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a combat set on the selected party unit: its job, its four ability words and its five items, then writes the unit back.

## Behavior

- V: the set record is the menu record +88 * set (fields from +376); a negative set does nothing. The job comes from the Status screen's set view (+136 of the 704-byte record at +3856 of its +72 child, or +2780 + 136 of the +112 child when the render manager's mode +13452 is 1500 or more); a job of 0 or less does nothing.
- V: sub_1402888E8(unit, job, 0) sets the job without the auto-equip; then PartyMenu_EquipAbilityWord(i, word | 0x1000, i == 1, 0) for i 1..4 (the 0x1000 is set as bit 12: `bts esi, 0Ch` at 0x140333528) with the set's words at +452 + 2i (row 1: a command of the same group as 0x1A takes the view's dword +404 instead).
- V: sub_1403331F8(j, 0, 0) empties the hands (j 0, 1), then sub_1403331F8(k, item, 0) for k 0..4 with the set's items at +442 + 2k.
- V: the menu record byte +375 = the set; PartyUnit_WriteBackToSave(unit) and JobScreen_RefreshAfterChange.

## State touched

- Calls: [sub_1402888E8](sub_1402888E8.md), [JobCommand_SameGroup](JobCommand_SameGroup.md), [PartyMenu_EquipAbilityWord](PartyMenu_EquipAbilityWord.md), [sub_1403331F8](sub_1403331F8.md), [PartyUnit_WriteBackToSave](PartyUnit_WriteBackToSave.md), [JobScreen_RefreshAfterChange](JobScreen_RefreshAfterChange.md)

## Notes

Was sub_1403333F0. Read in IDA (2026-12-11). A set holds the items of the five stock item slots and the words of the four stock ability slots only.

## Open questions

? what the second argument does (not read in the part studied).
