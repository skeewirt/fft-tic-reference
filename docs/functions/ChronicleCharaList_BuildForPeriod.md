# ChronicleCharaList_BuildForPeriod

- **Address:** `0x140174088`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ChronicleCharaList_BuildForPeriod(void *list, int period_index)`
- **Callers:** not recorded
- **Callees:** ChroniclePeriod_ListUnlocked, NxdTable_GetSetEntries, sub_140176758

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Collects the characters shown for one Chronicle period into the list gadget.

## Behavior

- V: the period index selects an unlocked period id (ChroniclePeriod_ListUnlocked); table 275 (cached in qword_143CDA6D0) row +0x14 gives the set key; the entries of that set in table 283 (NxdTable_GetSetEntries, cache qword_143CDA6D8) go as (key1, key2) pairs, at most 20, into the gadget (+2648 count, +2656 pairs); the cursor is reset and sub_140176758 runs.

## State touched

- Calls: [ChroniclePeriod_ListUnlocked](ChroniclePeriod_ListUnlocked.md), [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md)

## Open questions

None recorded.
