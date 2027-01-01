# UIAddon_LoadByRow

- **Address:** `0x1401D1A00`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAddon_LoadByRow(UIAddon *addon, int row)`
- **Callers:** every screen creator
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads a screen's layout: row of UI table 24 (`uiaddon.nxd`), whose `path` names the layout file.

## Behavior

- V: looks the row up in UI table 24 and, when it exists, loads the layout with `sub_1401D1A3C` using the row's `path`.
- V: the row's columns are consumed after the lookup: +8 (path) by UIAddon_LoadByPath, the byte copied to the add-on and the flag bytes by UIAddon_LoadByPath and UIAddon_ApplyRowToWidget, +4 (order) through UIAddon_ComputeOrderKey and UIAddonPriority; see the behaviour UIAddonRowFlagsAreCopiedToTheRootWidget.

## Referenced by

- Appears in flows: [ScreenAddonCreation](../flows/ScreenAddonCreation.md)
- Called by: [BookShelf_Open](BookShelf_Open.md), [Boot_Update](Boot_Update.md), [ChapterPicture_Show](ChapterPicture_Show.md), [ContinuousBattle_PickRow](ContinuousBattle_PickRow.md), [EventPreview_RunJobChangeScreen](EventPreview_RunJobChangeScreen.md), [Guide_OpenWindow](Guide_OpenWindow.md), [NovelReader_StateLoad](NovelReader_StateLoad.md), [TitleScene_Update](TitleScene_Update.md), [UISaveLoad_StateEnter](UISaveLoad_StateEnter.md), [WorldMapAgent_CreateAddons](WorldMapAgent_CreateAddons.md), [sub_140183658](sub_140183658.md)
- Observed behaviours: [UIAddonRowFlagsAreCopiedToTheRootWidget](../behaviors/UIAddonRowFlagsAreCopiedToTheRootWidget.md)
- Resolves registries: [UIAddonRows](../registries/UIAddonRows.md)

## Notes

Flow: ScreenAddonCreation. Registry: UIAddonRows.

## Open questions

None recorded.
