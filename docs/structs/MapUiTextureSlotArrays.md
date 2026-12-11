# MapUiTextureSlotArrays

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The per-slot arrays of the map UI texture manager (20 slots, object at g_CharaRenderer +148104): the frame timer, frame count, speed and pin flags loaded from RefinedBgUITexture rows.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="frame_timer"></a>`0x640` | frame_timer | `float[20]` | V | Frame timer per slot (0 at load); CharaRenderer_Update adds delta x the slot's speed each frame (0x1400D4DA6, 0x1400D4DBE). |  |
| <a id="frame_count"></a>`0x690` | frame_count | `int32[20]` | V | Wrap count per slot, from row word +0xE (0x1400CB000); loaded as the wrap value at 0x1400D4D9E. | [MapUITextures_Load](../functions/MapUITextures_Load.md) |
| <a id="speed"></a>`0x6E0` | speed | `float[20]` | V | 1.0 / row word +0xC per slot (0x1400CAFC8, 0x1400CAFDB); the timer's increment factor. | [MapUITextures_Load](../functions/MapUITextures_Load.md) |
| <a id="pin_flag_a"></a>`0x730` | pin_flag_a | `uint8[20]` | V | Row byte +0x10 per slot (0x1400CB023). | [MapUITextures_Load](../functions/MapUITextures_Load.md) |
| <a id="pin_flag_b"></a>`0x744` | pin_flag_b | `uint8[20]` | V | Row byte +0x11 per slot (0x1400CB045); when both flags are non-zero only frame 0 of the slot is used (MapUITextures_Load 0x1400CB11F, MapUITextures_GetFrameTexture 0x1400D57FC). | [MapUITextures_Load](../functions/MapUITextures_Load.md) |

## Behavior

- V: the per-slot texture records (40 bytes each, two vectors of TextureObj pointers for frame 0 and 1) are separate from these arrays and read by MapUITextures_GetFrameTexture.

## Notes

Offsets are relative to the manager object; the notes cite them as +1600, +1680, +1760, +1840 and +1860.

## Open questions

? why two flag bytes are both required to pin a slot.
