# WorldSituationBalloon_Layout

- **Address:** `0x1401790BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldSituationBalloon_Layout(void *board)`
- **Callers:** sub_140177690, sub_140177A14, sub_140177E10
- **Callees:** Language_ColumnIndex, NxdTable_GetSetEntries, GUINode_FindPartByName, GUINode_FindDescendant, GUINode_FindState, GUINode_PlayStateAtFrameEx, GUINode_SetPosition, UIName_Key, UIName_ReleaseKey, sub_1401795B4, sub_14017976C, sub_1401798A8, sub_1401799E4, sub_140179B20, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Places and animates the situation balloons of the current Chronicle period on the world-map board, from the WorldSituationBalloon rows.

## Behavior

- V: the set is the UIChroniclePeriod row (the current period, board +8024 as the index into the period list) dword +0x20; each row of the set (table 286) with a non-empty element name (+0x8) is placed.
- V: the tail corner (+0xC[k], or +0xC when the language value is 0) selects the tail placement routine: 'RT', 'RB', 'LT', 'LB' or a 'TL%02dTailPos' node.
- V: the 'Scale' state is played at the frame +0x60[k] (or +0x60) when it is >= 0; the 'Turn' state at the frame +0x6E[k].
- V: the element is moved to (+0x28[k] + base x, +0x44[k] + base y); the base is the part position stored in the board at +3184 + 8 * (index + 20 * set) by WorldSituationBalloon_StoreAnchors.
- V: k is Language_ColumnIndex(); element 0 of each array is the default.

## State touched

- Calls: [Language_ColumnIndex](Language_ColumnIndex.md), [NxdTable_GetSetEntries](NxdTable_GetSetEntries.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayStateAtFrameEx](GUINode_PlayStateAtFrameEx.md), [GUINode_SetPosition](GUINode_SetPosition.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_WorldSituationBalloonTable](../globals/g_WorldSituationBalloonTable.md)

## Referenced by

- Observed behaviours: [ChronicleColumnsNeverRead](../behaviors/ChronicleColumnsNeverRead.md), [PerLanguageValueArrays](../behaviors/PerLanguageValueArrays.md)

## Notes

The row layout (124 bytes) is in the behaviour PerLanguageValueArrays.

## Open questions

None recorded.
