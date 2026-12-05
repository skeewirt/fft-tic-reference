# EffectSpriteSpawnRecordsRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 46 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the EffectSpriteSpawnRecords table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="frame_script"></a>`0x0` | frame_script | `uint8` | V | index into the effect sprite frame-script list (frame, duration pairs) |
| <a id="frame_first"></a>`0x2` | frame_first | `uint8` | V | spawn window start (effect frame) |
| <a id="frame_end"></a>`0x3` | frame_end | `uint8` | V | spawn window end (exclusive) |
| <a id="max_live"></a>`0x4` | max_live | `uint8` | V | live sprite limit |
| <a id="anchor"></a>`0x6` | anchor | `uint16` | V | bits 0xE00: 0x400 caster point, 0x600 target point, else the base point |
| <a id="aim"></a>`0x8` | aim | `uint16` | V | bits 0x410: 0x10 toward the base point, 0x400 toward the target, 0x410 by the caster facing |
| <a id="offset"></a>`0xA` | offset | `int16[3]` | V | start offset |
| <a id="spread"></a>`0x10` | spread | `int16[3]` | V | ellipsoid semi-axes of the random start point |
| <a id="angle"></a>`0x16` | angle | `int16[3]` | V | direction angles (4096 per turn) |
| <a id="angle_spread"></a>`0x1C` | angle_spread | `int16[3]` | V | random widths of the angles |
| <a id="gravity"></a>`0x22` | gravity | `int16[2]` | V | gravity weight range (4096 = full) |
| <a id="speed"></a>`0x26` | speed | `int16[2]` | V | start speed range |
| <a id="count"></a>`0x2A` | count | `uint8` | V | sprites per call |
| <a id="life"></a>`0x2C` | life | `int8[2]` | V | lifetime range in frames; negative = until the frame script ends |

## Referenced by

- Described by tables: [EffectSpriteSpawnRecords](../tables/EffectSpriteSpawnRecords.md)

## Open questions

None recorded.
