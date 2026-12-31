# ChapterPicture_Show

- **Address:** `0x14033CCF0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void ChapterPicture_Show(...)`
- **Callers:** EventPanel_PickRow
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, UIAddon_LoadByRow, UIAgent_AttachAddon, UIAgent_DetachAddon, MemFile_Read, VramPage_CopyRect, SceneTask_WaitFrame, sub_14013BE7C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows one of the 13 full screen pictures of the event instruction 0x7D: the chapter titles (0 to 6), Game Over (7) and the pictures of the ending (8 to 12). It loads the file of the row and, where the ChapterFile row says so, creates the picture add-on of Enhanced.

## Behavior

- V: reads the ChapterFile row (nxd 239) of the chapter id and tests its byte +4 (column picture) at 0x14033CE35 and again at 0x14033D2E1; when it is 0 nothing is shown.
- V: when set it creates UIAddonFFTOChapterPicture (vtable 0x140710D90), loads its layout row 0x1D with UIAddon_LoadByRow, and when the add-on's byte +41 is non-zero passes the row byte +5 (column chapter, 0x14033CE63) to sub_14013BE7C; it then waits on the add-on.
- V: the file is that of the row in EventPanelRowsDefault, or in EventPanelRowsLanguage0 when the language dword of g_LanguageInfo +8 is 0: below row 8 the .tex and the .clut file of the name, from row 8 on the one file of the name (fftpack/tex/end/end1.bin to end5.bin).
- V: a picture of the ending fades in. With g_ShopModeGate 1 it stays until the byte at +33 of g_EventControl is 0, else for a fixed number of seconds of 60 frames: row 8 25 (21 in language 0), row 9 50 (62 in language 0, 76 in language 2), row 10 24 (20 in language 0), row 11 30, row 12 10. All but row 12 end early when the scene is skipped.
- V: byte +4 is 'create the picture add-on', byte +5 the number put into the texture name of UILoadTexturePath row 19 (ui/ffto/system/textureparts/c%d_uitx) by sub_14013BE7C.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [UIAddon_LoadByRow](UIAddon_LoadByRow.md), [UIAgent_AttachAddon](UIAgent_AttachAddon.md), [UIAgent_DetachAddon](UIAgent_DetachAddon.md), [MemFile_Read](MemFile_Read.md), [VramPage_CopyRect](VramPage_CopyRect.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md)

## Referenced by

- Called by: [EventPanel_PickRow](EventPanel_PickRow.md), [EventPanel_ShowTask](EventPanel_ShowTask.md)
- Observed behaviours: [ChapterPictureFromChapterFile](../behaviors/ChapterPictureFromChapterFile.md)
- Reads tables: [EventPanelRowsDefault](../tables/EventPanelRowsDefault.md), [EventPanelRowsLanguage0](../tables/EventPanelRowsLanguage0.md)

## Notes

Reads ChapterFile +4 and +5. The label is a stale database name; the address is what identifies the routine.

## Open questions

None recorded.
