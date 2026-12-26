# UnitCardRecord

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 328 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One unit's card on the menus' unit lists (made by sub_140115024). Only the fields that name the unit were read.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="list_place"></a>`0xB4` | list_place | `uint8` | V | The unit's place in the menus' list. |
| <a id="unused_ba"></a>`0xBA` | unused_ba | `uint8[2]` | V | Not used. |
| <a id="drawing_slot"></a>`0xBC` | drawing_slot | `uint32` | V | The drawing slot of its figure: the same number as the place. |

## Open questions

? the other fields.
