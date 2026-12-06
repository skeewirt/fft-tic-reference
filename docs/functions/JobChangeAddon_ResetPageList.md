# JobChangeAddon_ResetPageList

- **Address:** `0x14012EF90`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void JobChangeAddon_ResetPageList(UIAddonFFTOUnitJobChange2 *addon, int count, int tab, char show)`
- **Callers:** JobScreen_OpenJobPage
- **Callees:** GUIList_SetCount, sub_1402A5ED8, sub_1402A3470

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Before JobScreen_OpenJobPage adds its rows: sets the job page list's count, or hides it, and empties its rows.

## Behavior

- V: show set: GUIList_SetCount(addon + 3544, count, tab, 0, 1) and, when the selected job record index (+19016) is 0..18, sub_1402A5ED8 with that record (addon + 8832 + 148 x index); show clear: sub_1402A3470(addon + 3544). Then the job page rows (+11656) are emptied (end = first).

## State touched

- Calls: [GUIList_SetCount](GUIList_SetCount.md), [sub_1402A3470](sub_1402A3470.md)

## Referenced by

- Called by: [JobScreen_OpenJobPage](JobScreen_OpenJobPage.md)

## Notes

Name is ours (was sub_14012EF90).

## Open questions

None recorded.
