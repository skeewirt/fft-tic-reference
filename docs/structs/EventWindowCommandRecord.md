# EventWindowCommandRecord

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One recorded command tag of an event window text: where it sat in the text and its value.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="text_offset"></a>`0x0` | text_offset | `uint32` | V | Offset in the cleaned text. |
| <a id="value"></a>`0x4` | value | `uint32` | V | The number after = in <name=value> (0 when absent). |
| <a id="index"></a>`0x8` | index | `uint32` | V | Index of the command word (see EventWindowCommandWords). |

## Behavior

- V: pushed by EventText_ParseCommands for the indexes 0, 1, 2, 4, 5, 6 into the vector at window +112 / +120.

## Referenced by

- Written by: [EventText_ParseCommands](../functions/EventText_ParseCommands.md)

## Open questions

None recorded.
