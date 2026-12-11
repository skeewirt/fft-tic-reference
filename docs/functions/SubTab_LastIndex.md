# SubTab_LastIndex

- **Address:** `0x140336788`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int SubTab_LastIndex(int slot_kind, int alt)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the index of the last tab of the sub-tab set a screen kind uses.

## Behavior

- V: row of table 62 (+0x4, or +0xC for the alternative) gives the set key of table 61; the answer is the entry count - 1 (cache qword_143CDA8E0).

## State touched

- Reads: [g_UISubTabTable](../globals/g_UISubTabTable.md)

## Referenced by

- Called by: [EquipItemList_Build](EquipItemList_Build.md), [EquipItemList_BuildSorted](EquipItemList_BuildSorted.md)

## Open questions

None recorded.
