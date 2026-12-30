# TavernLevelUp_Open

- **Address:** `0x1402D3838`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `char TavernLevelUp_Open(int level)`
- **Callers:** sub_1402D34D4
- **Callees:** TavernScreen_SetState, PreviewUnit_BuildRecord, sub_1401A68D8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the tavern's page 'Level up!' with the party's leader and a new level for the treasures or the wonders found.

## Behavior

- V: the tavern's screen goes to state 20; the unit's figure is PreviewUnit_BuildRecord(record, 0, 0, 0, ?, 56, 1): save record 0.
- V: the argument is the answer of Errand_TreasureMilestone, the level reached; it goes to the page with the high dword of g_ErrandGrade (1 a treasure, 2 a wonder), which chooses the title.
- V: it is no part of an ordinary report: Errand_Finish leads here (sub_1402D3400, screen kind 55) only when Errand_TreasureMilestone is not 0, so after a success whose find brings the number of finds to one of the milestones: treasures 1, 4, 8, 12, 16, 20, 24, 31; wonders 1, 3, 6, 8, 10, 12, 14, 16.
- V (seen live 2026-12-30): the first treasure: 'I suppose you can call yourself a treasure hunter now!', then 'Level up!', the leader's figure and 'Treasure Hunter Level 1'. A failed errand ends without the page.

## State touched

- Calls: [TavernScreen_SetState](TavernScreen_SetState.md), [PreviewUnit_BuildRecord](PreviewUnit_BuildRecord.md)

## Notes

Name is ours.

## Open questions

None recorded.
