# Battle_StoreActionForMimics

- **Address:** `0x14030D0E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Battle_StoreActionForMimics(BattleUnit *unit)`
- **Callers:** BattleAct_BeginAction
- **Callees:** Mem_CopyChecked, BattleRange_MarkRing

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

As a unit's action starts, stores it for the units of job 93 (the Mime) to copy after the turn; a job-93 unit's own action is not stored.

## Behavior

- V: returns at once when the unit's job byte (+3) is 93.
- V: copies the unit's 20-byte action request (+0x1A0) to 0x14186AFAC (actor slot at +0, skillset at +1, ability word at +2, target kind at +10 and slot at +11, target tile at +12 / +16).
- V: a request aimed at a unit (kind 6) takes that unit's tile from the preview table; BattleRange_MarkRing returning 2 clears the offset (dword 0x14186AFA8), else the offset from the actor's tile is stored as two words at 0x14186AFA8.
- V: stores the actor's facing (+0x51 & 0xF) at 0x14186AFA0, its side (+5 & 0x30) at +6, its words +0x20 / +0x24 at +2 / +4, and sets byte +1 = 1: the flag Battle_TurnEngine phase 13 tests before it marks the mimics.

## State touched

- Calls: [Mem_CopyChecked](Mem_CopyChecked.md), [BattleRange_MarkRing](BattleRange_MarkRing.md)

## Referenced by

- Called by: [BattleAct_BeginAction](BattleAct_BeginAction.md)
- Observed behaviours: [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md)

## Notes

Phase 14 of Battle_TurnEngine clears byte +1 again after running sub_14030D1CC for every marked unit.

## Open questions

None recorded.
