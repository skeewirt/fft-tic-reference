# UIAddonRowFlagsAreCopiedToTheRootWidget

- **Kind:** observed behaviour
- **Scope:** engine (UIAddon, UIAddonPriority)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [UIAddon_LoadByRow](../functions/UIAddon_LoadByRow.md), [UIAddon_LoadByPath](../functions/UIAddon_LoadByPath.md), [UIAddon_ApplyRowToWidget](../functions/UIAddon_ApplyRowToWidget.md), [UIAddon_ComputeOrderKey](../functions/UIAddon_ComputeOrderKey.md), [UIAddon_PreloadStep](../functions/UIAddon_PreloadStep.md), [UIAddon_OnEventBase](../functions/UIAddon_OnEventBase.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Each screen's UIAddon row decides its layout path, preload, order key and a handful of flag bytes on the screen's root widget; the order can be shifted by a UIAddonPriority row.

## Behavior

- V: +8 (path) names the layout file; '#' is a name that resolves to a built-in handler (UIAddon_LoadByPath). +0x18 (preload) makes UIAddon_PreloadStep queue the layout at start.
- V: +4 (order) becomes widget word +0x3E; UIAddonPriority (81) adds row +8 (order_offset) to the order of the UIAddon named by its +4 (ui_addon).
- V: +0x0C..+0x17 become bits 0..11 of the widget's flag mask (+0x58); +0x19 and +0x1A decide whether and how the screen is activated at load (+0x1A groups several screens, UIAgent_ActivateGroupedAddons).
- V: +0x1B is copied to the add-on's byte +0x2E at load; EventControl_UpdateGuide uses guide id 503 when it is set.
- V: +0x1D and +0x1E are read by the input and shown events (UIAddon_OnEventBase); +0x1C, +0x1F and +0x20 go to widget +0x4F, +0x30 and +0x53.

## Open questions

? what the widget bytes +0x4E, +0x4F, +0x53 and dword +0x30 control in the GUI core.
