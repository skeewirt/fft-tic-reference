# UIAddon_ComputeOrderKey

- **Address:** `0x1401D1F28`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIAddon_ComputeOrderKey(UIAddon *addon, int priorityKey)`
- **Callers:** not followed
- **Callees:** UITable_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the root widget's draw-order key from a UIAddonPriority row.

## Behavior

- V: row = UIAddonPriority (81) of the key; its +4 (ui_addon) is a UIAddon key, and widget word +0x3E = row +8 (order_offset, added at 0x1401D1F61) + the UIAddon row's +4 (order).
- V: with no row the key is 0.

## State touched

- Calls: [UITable_GetRow](UITable_GetRow.md)

## Referenced by

- Observed behaviours: [UIAddonRowFlagsAreCopiedToTheRootWidget](../behaviors/UIAddonRowFlagsAreCopiedToTheRootWidget.md)

## Notes

Name is ours. The widget's +0x3E word is what GUICore_UpdateWidgets sorts the widgets by (an insertion sort). UIAddonPriority +0 is never read.

## Open questions

None recorded.
