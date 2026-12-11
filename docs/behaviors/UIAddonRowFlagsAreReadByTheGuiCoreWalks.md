# UIAddonRowFlagsAreReadByTheGuiCoreWalks

- **Kind:** observed behaviour
- **Scope:** engine (UIAddon row flags)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [UIAddon_ApplyRowToWidget](../functions/UIAddon_ApplyRowToWidget.md), [UIAgent_ActivateGroupedAddons](../functions/UIAgent_ActivateGroupedAddons.md), [sub_1401D1E30](../functions/sub_1401D1E30.md), [GUICore_UpdateFrame](../functions/GUICore_UpdateFrame.md), [GUICore_CommitFrame](../functions/GUICore_CommitFrame.md), [GUICore_TickWidget](../functions/GUICore_TickWidget.md), [UIAddonRootWidgetFlags](../structs/UIAddonRootWidgetFlags.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the UIAddon row columns that reach the root widget do in the GUI core: whether the screen is shown at load, whether it is shown with its group, whether it blocks the widgets behind it, whether it may be skipped, and which frame delta its animation uses.

## Behavior

- V: activates_on_apply (+0x19) gates both the 'blocks the widgets behind' byte and the activation step; a row without it installs the widget but never shows it.
- V: grouped_activation (+0x1A) chooses grouped activation (UIAgent_ActivateGroupedAddons) over single activation (sub_1401D1E30): a group is shown together once every member add-on's byte +0x29 is set.
- V: blocks_widgets_behind (+0x1E), together with +0x19, becomes widget byte +0x4E: while the widget is shown the input and hit-test walks of GUICore_UpdateFrame stop at it, so widgets behind it get no input; the shown event copies +0x1E alone.
- V: no_skip (+0x1C) = 0 marks the widget 'skip' (+0x4F) when g_InputModule byte +13728 is set; a skipped widget gets no input, is not hit-tested and is not drawn. That byte has only a store of 0 and this read in the executable, so no widget is marked in this build.
- V: tick_time_source (+0x1F) is stored as widget dword +0x30: 0 gives the widget the slowed UI delta, 1 the game-step delta, any other value no tick (GUICore_TickWidget).

## Open questions

? what the row's +0x20 byte (stored to widget +0x53) does: it has no reader.
