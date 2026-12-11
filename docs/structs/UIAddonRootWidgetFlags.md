# UIAddonRootWidgetFlags

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The root widget fields that a UIAddon row (nxd 24) sets when its screen's layout is loaded (UIAddon_ApplyRowToWidget).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="from_row_1f"></a>`0x30` | from_row_1f | `uint32` | V | 1 when UIAddon row +0x1F is non-zero (unknown1f); GUICore_TickWidget reads it as the tick time source: 0 = the slowed UI delta, 1 = the game-step delta, any other value = no tick (UIAddon column tick_time_source). |
| <a id="order"></a>`0x3E` | order | `uint16` | V | The row's order word (+4), changed by UIAddonPriority (UIAddon_ComputeOrderKey); GUICore_UpdateWidgets sorts the widgets by it with an insertion sort. |
| <a id="input_flag"></a>`0x4D` | input_flag | `uint8` | V | Cleared at load; the input event of UIAddon_OnEventBase sets it to (input accepted and row +0x1D non-zero). |
| <a id="active_flag"></a>`0x4E` | active_flag | `uint8` | V | Row +0x1E and +0x19 together at load; the shown event copies +0x1E alone. Tested by GUICore_UpdateFrame at 0x1403D708C and 0x1403D71E3: a shown widget with it set ends the input walk and the hit-test walk, so widgets behind it get no input (UIAddon column blocks_widgets_behind). |
| <a id="flag_4f"></a>`0x4F` | flag_4f | `uint8` | V | 1 when row +0x1C is 0 and g_InputModule +13728 is set; skipped by the input walk and the hit-test walk of GUICore_UpdateFrame and by the draw loop of GUICore_CommitFrame (a skipped widget is not drawn); that input-module byte is never set in this build, so the mark is never applied (UIAddon column no_skip). |
| <a id="byte_53"></a>`0x53` | byte_53 | `uint8` | V | The row's +0x20 byte (stock 1..255 on some rows); only written, no reader found. |
| <a id="flag_mask"></a>`0x58` | flag_mask | `uint32[]` | V | Bits 0..11 = the row's twelve flag bytes +0x0C..+0x17 (widget_flag_0..11). |

## Behavior

- V: written by UIAddon_ApplyRowToWidget; read by GUICore_UpdateWidgets (+0x3E), GUICore_UpdateFrame and GUICore_CommitFrame.

## Referenced by

- Observed behaviours: [UIAddonRowFlagsAreReadByTheGuiCoreWalks](../behaviors/UIAddonRowFlagsAreReadByTheGuiCoreWalks.md)

## Notes

Only the fields a UIAddon row sets are listed; the widget has many more.

## Open questions

? the role of the widget byte +0x53 (written, never read).
