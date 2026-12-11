# UIAddon_ApplyRowToWidget

- **Address:** `0x1401D1C6C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAddon_ApplyRowToWidget(UIAddon *addon)`
- **Callers:** UIAddon_LoadByPath (the load path)
- **Callees:** UIAgent_ActivateGroupedAddons, sub_1401D1E30, sub_1403FD290

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After a screen's layout is loaded, copies the add-on's UIAddon row (table 24) flags into its root widget and activates it.

## Behavior

- V: row = UIAddon row of the add-on's id (add-on +36). Widget +0x30 = (row +0x1F != 0); widget word +0x3E = the row's word +4 (order); widget byte +0x4E = (row +0x1E and +0x19 both non-zero); widget byte +0x4D = 0; widget byte +0x53 = row +0x20.
- V: when row +0x1C is 0 and g_InputModule byte +13728 is set, widget byte +0x4F = 1.
- V: the twelve bytes +0x0C..+0x17 (widget_flag_0..11; a 12-iteration loop from +0x0C) become bits 0..11 of the widget's dword mask at +0x58 (set when the byte is non-zero).
- V: calls the widget's and the add-on's virtual slots 4, then sub_1403FD290; when row +0x19 is non-zero it activates the add-on: with row +0x1A non-zero through UIAgent_ActivateGroupedAddons on the owning agent, else through sub_1401D1E30.
- V: ends by sending the owning agent a message (code 65537).
- V: g_InputModule byte +13728 (0x35A0) has exactly two sites in the executable, a store of 0 in InputModule_Init and this read, so the widget byte +0x4F is never set in this build.
- V: widget +0x4E is read by GUICore_UpdateFrame at both of its walks (0x1403D708C input, 0x1403D71E3 hit test): a shown widget with it set stops the walk, so widgets behind it receive no input; +0x4F is skipped by the input walk, the hit-test walk and the draw loop of GUICore_CommitFrame; +0x53 is written here and read nowhere; widget dword +0x30 selects the tick time source (GUICore_TickWidget).

## State touched

- Calls: [UIAgent_ActivateGroupedAddons](UIAgent_ActivateGroupedAddons.md), [sub_1401D1E30](sub_1401D1E30.md)
- Reads: [g_InputModule](../globals/g_InputModule.md)

## Referenced by

- Observed behaviours: [SettingsAndUiTableColumnsNothingReads](../behaviors/SettingsAndUiTableColumnsNothingReads.md), [UIAddonRowFlagsAreCopiedToTheRootWidget](../behaviors/UIAddonRowFlagsAreCopiedToTheRootWidget.md), [UIAddonRowFlagsAreReadByTheGuiCoreWalks](../behaviors/UIAddonRowFlagsAreReadByTheGuiCoreWalks.md)

## Notes

Name is ours. Row +0x1B is copied to add-on +0x2E elsewhere (UIAddon_LoadByPath); +0x1D and +0x1E are read at the input and shown events (UIAddon_OnEventBase).

## Open questions

? the role of the widget byte +0x53 (written here, read by no code found).
