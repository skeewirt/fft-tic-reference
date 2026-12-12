# CombatSet_Save

- **Address:** `0x140337F50`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CombatSet_Save(void)`
- **Callers:** sub_140336F5C (the set screen's Save and Rename and Save)
- **Callees:** CombatSet_SelectedIndex, PartyUnit_WriteBackToSave, JobScreen_RefreshAfterChange

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Saves the selected party unit's job, five item words and five ability words into the combat set the set screen has selected.

## Behavior

- V: the set is CombatSet_SelectedIndex(); the record is the menu record +376 + 88 * set.
- V: for k 0..4 it copies the unit's item word +84 + 2k to the set's +442 + 2k (set +66) and the ability word +94 + 2k (the job command, then the second command, reaction, support, movement) to +452 + 2k (set +76).
- V: the set's byte +462 (set +86) = the unit's job byte +36; +463 (set +87) = 1 when the grip word +64 is above 0.
- V: when the set is the one marked applied (menu record +375) the mark is cleared (0xFF); then PartyUnit_WriteBackToSave, JobScreen_RefreshAfterChange and a refresh of the set view.
- V (seen live 2026-12-12): Ramza as a Duelist saved into set 1: items 0, 0, 159, 188, 208; words 227, 20, 521, 0, 0; job 174.

## State touched

- Calls: [CombatSet_SelectedIndex](CombatSet_SelectedIndex.md), [PartyUnit_WriteBackToSave](PartyUnit_WriteBackToSave.md), [JobScreen_RefreshAfterChange](JobScreen_RefreshAfterChange.md)

## Notes

Was sub_140337F50. Read in IDA (2026-12-12). The set keeps no name change here (the name is the set record's first bytes, written by the name entry).

## Open questions

None recorded.
