# ChapterPicture_Show

- **Address:** `0x14033CCF0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void ChapterPicture_Show(...)`
- **Callers:** EventPanel_PickRow
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, UIAddon_LoadByRow, UIAgent_AttachAddon, UIAgent_DetachAddon, MemFile_Read, VramPage_CopyRect, SceneTask_WaitFrame, sub_14013BE7C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the chapter picture scene: reads the ChapterFile row of the chapter, creates the chapter-picture add-on and loads the chapter's texture and palette files.

## Behavior

- V: reads the ChapterFile row (nxd 239) of the chapter id and tests its byte +4 (column picture) at 0x14033CE35 and again at 0x14033D2E1; when it is 0 nothing is shown.
- V: when set it creates UIAddonFFTOChapterPicture (vtable 0x140710D90), loads its layout row 0x1D with UIAddon_LoadByRow, and when the add-on's byte +41 is non-zero passes the row byte +5 (column chapter, 0x14033CE63) to sub_14013BE7C; it then waits on the add-on.
- V: loads the chapter's .tex and .clut files, chosen from two path tables, with the language dword of g_LanguageInfo +8.
- I: byte +4 is 'play the chapter picture', byte +5 the picture's chapter index.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [UIAddon_LoadByRow](UIAddon_LoadByRow.md), [UIAgent_AttachAddon](UIAgent_AttachAddon.md), [UIAgent_DetachAddon](UIAgent_DetachAddon.md), [MemFile_Read](MemFile_Read.md), [VramPage_CopyRect](VramPage_CopyRect.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md)

## Referenced by

- Called by: [EventPanel_PickRow](EventPanel_PickRow.md), [EventPanel_ShowTask](EventPanel_ShowTask.md)
- Observed behaviours: [ChapterPictureFromChapterFile](../behaviors/ChapterPictureFromChapterFile.md)

## Notes

Reads ChapterFile +4 and +5. The label is a stale database name; the address is what identifies the routine.

## Open questions

None recorded.
