# EventPreview_RunJobChangeScreen

- **Address:** `0x140214828`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EventPreview_RunJobChangeScreen(void)`
- **Callers:** EventPreviewUnits_RunFrames (at its end, after the betrayal pass)
- **Callees:** sub_1402B20C0, PlaceCaption_Hide, sub_1401DB4E4, sub_14013C188, sub_1401CA03C, UIAddon_LoadByRow, UnitInfo_FillFromBattleUnit, UIGuide_Show, sub_1400FC800, sub_1401D1EAC, sub_1400EDC68, UIAgent_DetachAddon, SceneTask_WaitFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the in-battle job change screen (the two-figure 'before / after' view) when two battle units carry the job-change flags, and runs it to its end.

## Behavior

- V: walks the 21 battle units (g_PreviewUnitTable, 512 bytes each): a used unit whose flag dword +504 has bit 8 (tested with a bit-test instruction, so 0x100 does not appear as an immediate) becomes figure A, else one with bit 9 (0x200) becomes figure B (OverrideEntryData job_change_before / job_change_after).
- V: with both A and B: sub_1402B20C0, EventControl +34 = 257, creates the addon (UIAddonRamzaJobChange_Create) at the battle UI agent +152 and loads UI addon row 31 (the layout ui/ffto/event/ffto_ramza_jobchange.uib), fills UnitInfo agent +200 from A and +412 from B (UnitInfo_FillFromBattleUnit), sets agent +196 = 1 and runs the states until they reach 0.
- V: state 3 (once the addon is idle) shows guide 7021 (UIGuide_Show) and sets state 4; state 4 waits for sub_1400FC800(0), hides the addon (sub_1401D1EAC) and sets state 5; state 5 unregisters the two sprite slots (sub_1400EDC68 on addon +48 / +80) and sets state 6; state 6 detaches the addon, sets g_ScreenFadeMode = 1 and state 0.
- I: states 1 and 2 are driven by sub_14013F2C4, which sets state 3 after UIAddonRamzaJobChange_SetUnits has run.

## State touched

- Calls: [PlaceCaption_Hide](PlaceCaption_Hide.md), [UIAddon_LoadByRow](UIAddon_LoadByRow.md), [UnitInfo_FillFromBattleUnit](UnitInfo_FillFromBattleUnit.md), [UIGuide_Show](UIGuide_Show.md), [sub_1401D1EAC](sub_1401D1EAC.md), [UIAgent_DetachAddon](UIAgent_DetachAddon.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Appears in flows: [InBattleJobChangeScreen](../flows/InBattleJobChangeScreen.md), [InBattleJobChangeScreen](../flows/InBattleJobChangeScreen.md)
- Called by: [EventPreviewUnits_RunFrames](EventPreviewUnits_RunFrames.md)

## Notes

Reads g_PreviewUnitTable (unit +1, +504). The stock data flags the pair only in battle 311 (entries 4 and 3) (I, from the census of the rows). sub_14013C188 is called here but was not read.

## Open questions

? what sub_14013C188 does; ? the states 1 and 2 driver (sub_14013F2C4) beyond its call of UIAddonRamzaJobChange_SetUnits.
