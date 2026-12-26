# SceneSlotDrawBlock

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 1104 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the Enhanced renderer keeps for the 16 drawing slots: depth boxes, a light and a highlight each. The pointer to it is at g_CharaRenderer + 0x242A0.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by | Read by |
|---|---|---|---|---|---|---|
| <a id="depth_boxes"></a>`0x0` | depth_boxes | `uint8[320]` | V | 16 rows of 20 bytes, by drawing slot: x from, x to, z from, z to (words read unsigned), and a signed amount added to the draw depth of a unit standing inside. | [CharaRender_LoadMapLights](../functions/CharaRender_LoadMapLights.md) | [UnitSprite_DepthSort](../functions/UnitSprite_DepthSort.md) |
| <a id="event"></a>`0x140` | event | `int32` | V | The number of the event the rows were filled for, -1 for none. | [CharaRender_LoadMapLights](../functions/CharaRender_LoadMapLights.md) |  |
| <a id="character_missing"></a>`0x144` | character_missing | `uint8` | V | 1: a character of the event's rows was not on the field yet. |  |  |
| <a id="fill_again"></a>`0x145` | fill_again | `uint8` | V | 1: fill the rows again; a unit built while +0x144 is set asks for it. |  |  |
| <a id="lights"></a>`0x148` | lights | `uint8[640]` | V | 16 lights of 40 bytes, by drawing slot (HdUnitLightRecord). |  |  |
| <a id="highlights"></a>`0x3C8` | highlights | `uint8[128]` | V | 16 highlights of 8 bytes, by drawing slot. |  |  |
| <a id="renderer_byte_448"></a>`0x448` | renderer_byte_448 | `uint8` | V | A byte of the whole renderer, not of a slot. |  |  |
| <a id="renderer_byte_449"></a>`0x449` | renderer_byte_449 | `uint8` | V | A byte of the whole renderer, not of a slot. |  |  |

## Behavior

- V: CharaRender_LoadMapLights clears the rows and the fields up to +0x147 together and fills them from EventCharaDraw rows; UnitSprite_DepthSort is the reader of the rows.
- V: the block is reached by 24 instructions in 19 functions, and by three calls that hand its address on; none of them tests the slot's number.

## Referenced by

- Observed behaviours: [ResultLabelsRunOnlyInsideTheDrawDepthRange](../behaviors/ResultLabelsRunOnlyInsideTheDrawDepthRange.md)

## Open questions

None recorded.
