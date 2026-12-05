# DrawList_Reset

- **Address:** `0x1403CA794`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void DrawList_Reset(DrawList *list)`
- **Callers:** DrawList_Submit, GameTasks_RunFrameSteps, sub_1402569F8
- **Callees:** memset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Empties a draw list: zeroes its 152-byte records and its counters.

## Behavior

- V: when the list holds records, memset(records, 0, 152 x count); then the count (+0), the flag byte (+4) and the running total (+40) are set to 0.
- V: so a record field no builder writes (such as +20, written only with 1) reads 0.

## Notes

Name is ours (was sub_1403CA794).

## Open questions

None recorded.
