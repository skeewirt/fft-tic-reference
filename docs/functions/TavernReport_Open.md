# TavernReport_Open

- **Address:** `0x1402D3838`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `char TavernReport_Open(int milestone)`
- **Callers:** sub_1402D34D4
- **Callees:** TavernScreen_SetState, PreviewUnit_BuildRecord, sub_1401A68D8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the page of the tavern that shows how an errand went.

## Behavior

- V: the tavern's screen goes to state 20; the unit's figure is PreviewUnit_BuildRecord(record, 0, 0, 0, ?, 56, 1): save record 0.
- V: the argument is the answer of Errand_TreasureMilestone; it goes to the page with the high dword of g_ErrandGrade.

## State touched

- Calls: [TavernScreen_SetState](TavernScreen_SetState.md), [PreviewUnit_BuildRecord](PreviewUnit_BuildRecord.md)

## Notes

Name is ours.

## Open questions

None recorded.
