# Guild_ScreenAction

- **Address:** `0x1402EEE30`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void Guild_ScreenAction(void)`
- **Callers:** Shop_Open, sub_1402EEC78, sub_1402EECA0 (and a table entry at 0x140680A40)
- **Callees:** Guild_MakeCandidates, Guild_RemoveHired, UnitVoice_PlayForUnit, PartyUnit_BuildFromRecord, Party_AddGil, UnitWork_BuildForSlot, Inventory_SellOverflow, JobScreen_RefreshAfterChange, GUINode_PlayShowHide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Warriors' Guild screen's action handler: it moves the screen between its pages (the Recruit list, a candidate's page, the fee, the hire) and answers the footer actions, among them 'Listen to Voice'.

## Behavior

- V: state 13 clears the gate byte 0x142FEC54A; state 0x2B (the Recruit page) calls Guild_MakeCandidates only while that byte is 0, then sets it to 1.
- V: state 0x18 (the hire) pays the fee, copies the 564 bytes of candidate g_SelectedUnitIndex into the save record named by the i16 at +44 of g_PartyUnits[g_SelectedUnitIndex], then calls Guild_RemoveHired.
- V: one action stops the unit voice player (sub_1401D78C0), picks one of the voice kinds 2, 3 and 5 at random and calls UnitVoice_PlayForUnit with the job byte (+2) and the name number (+0x230) of candidate g_SelectedUnitIndex in the candidate array (564-byte records at 0x1408E6CB0; the code reads the two fields base-relative, as 0x8E6CB2 and 0x8E6EE0 plus 564 times the index); seen live 2026-12-12: pad R3, the footer's 'Listen to Voice', runs it.
- I: the action is chosen by a switch on the UI action id (the code subtracts 45 and steps through the cases); which id each footer button sends was not read.

## State touched

- Calls: [Guild_MakeCandidates](Guild_MakeCandidates.md), [Guild_RemoveHired](Guild_RemoveHired.md), [UnitVoice_PlayForUnit](UnitVoice_PlayForUnit.md), [Party_AddGil](Party_AddGil.md), [UnitWork_BuildForSlot](UnitWork_BuildForSlot.md), [Inventory_SellOverflow](Inventory_SellOverflow.md), [JobScreen_RefreshAfterChange](JobScreen_RefreshAfterChange.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md)

## Referenced by

- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md)

## Notes

The name is ours (the database label was sub_1402EEE30). The state numbers are from an earlier reading of the guild screen (behaviour WarriorsGuildCandidatesAreMadeEachVisit).

## Open questions

? the full list of its states and actions (607 lines of decompilation; only the ones above were read).
