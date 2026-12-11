# ConfigMenuListEntry

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One entry of the settings screen's row list (the list ConfigMenu_FillCategoryRows builds): the item, its value and whether it is enabled.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="item_id"></a>`0x0` | item_id | `int32` | V | The ConfigItem row id. |
| <a id="value"></a>`0x4` | value | `int32` | V | The row's current value (the add-on's value array entry at +1248 + 4 * item); ConfigMenu_StoreRowValue updates it. |
| <a id="enabled"></a>`0x8` | enabled | `uint8` | V | 1 when the row is selectable; ConfigMenu_LayoutRow disables the row's components when it is 0. |

## Behavior

- V: read by ConfigMenu_LayoutRow, written by ConfigMenu_FillCategoryRows (enabled byte 1) and ConfigMenu_StoreRowValue (value).

## Notes

The entries sit in vectors of the add-on (UIAddonFFTOConfig).

## Open questions

None recorded.
