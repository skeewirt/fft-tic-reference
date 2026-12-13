# TheLeaderIsCharacterByteOneToThree

- **Kind:** observed behaviour
- **Scope:** engine (leader tests)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md), [Unit_BuildFromRecord](../functions/Unit_BuildFromRecord.md), [SaveData_FindRamzaRecord](../functions/SaveData_FindRamzaRecord.md), [SaveWork_PackFromLive](../functions/SaveWork_PackFromLive.md), [SaveWork_PackFromParty](../functions/SaveWork_PackFromParty.md), [SaveHeader_FillBattleFields](../functions/SaveHeader_FillBattleFields.md), [Party_DismissSelected](../functions/Party_DismissSelected.md), [JobChange_PreviewScreenStep](../functions/JobChange_PreviewScreenStep.md), [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md), [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md), [Battle_BuildRosterTeam](../functions/Battle_BuildRosterTeam.md), [Battle_AddJoinedUnit](../functions/Battle_AddJoinedUnit.md), [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md), [AfterBattle_ListBraveFaithWarnings](../functions/AfterBattle_ListBraveFaithWarnings.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The leader is the unit whose character byte is 1, 2 or 3 (one byte per chapter form). The game finds the leader's save record by that test, refuses to dismiss it, copies its birthday to a new leader unit, rewrites the byte when a battle entry names another leader form, and loses the battle when no unit of 1..3 is left.

## Behavior

- V: Unit_ApplySpawnRecord: a spawn entry whose byte is 1..3, with entry +4 = 0 and without the from-guest-record bit, finds the first live save record whose byte is 3 or less and writes the entry's byte into it, its job byte too while that is below 3; the job command byte is rewritten from the new byte's job row and the learned bits of the old skillset are carried to the new one.
- V: Unit_BuildFromRecord: a unit whose byte is 3 or less takes the birthday and zodiac of the first live save record whose byte is below 4.
- V: SaveData_FindRamzaRecord, SaveWork_PackFromLive, SaveWork_PackFromParty, SaveHeader_FillBattleFields and two unnamed readers (sub_1402C83C0, sub_1402B803C) find the leader as the save or party record whose byte minus 1 is at most 2.
- V: Party_DismissSelected and JobChange_PreviewScreenStep refuse a unit whose byte is 1..3 and a unit of save record 50 or above.
- V: BattleMsg_Dispatch asks Unit_FindByCharacter for 1, 2 and 3; when one answers -3 (the unit is a crystal, a chest or gone) or Battle_CheckOutcome is negative, and scene variable 509 reads 0, it starts event 400 (the loss).
- V: Battle_BuildRosterTeam and Battle_AddJoinedUnit give a unit whose byte is 1..3 that byte as its event unit number (+401); the other placed party units get numbers from 120 (Battle_BuildRosterTeam counts up from 120, or down from -2 in its second mode).
- V: AfterBattle_StoreUnits writes a leader back to its save record without the guest flag; the after-battle Brave / Faith lists skip a unit whose byte or event number is 1..3.

## Open questions

None recorded.
