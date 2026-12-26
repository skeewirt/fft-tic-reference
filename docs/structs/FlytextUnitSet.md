# FlytextUnitSet

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 144 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The labels for damage numbers and the like over one unit. The window for them (0xC08 bytes) has 21 sets from +0x30, by battle slot.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="part"></a>`0x0` | part | `void *` | V | The layout part `FieldUnitNN`. |
| <a id="component"></a>`0x8` | component | `void *` | V | Its component. |
| <a id="label_parts"></a>`0x10` | label_parts | `void *[8]` | V | The eight labels' layout parts (visible byte at part +0x1A0). |
| <a id="label_components"></a>`0x50` | label_components | `void *[8]` | I | The eight labels' components. |

## Behavior

- V: the float at window +0xC00 is the speed the labels' animations were last given; UnitFlytext_HideLabels sets it back to 1.0.

## Open questions

None recorded.
