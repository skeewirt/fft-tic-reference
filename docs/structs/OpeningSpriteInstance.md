# OpeningSpriteInstance

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One running opening sprite animation (runtime): the scene keeps a list of them (qword_141876FA0, count dword_141876F90).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="flags"></a>`0x0` | flags | `uint32` | V | Bit 0: animated script, stepped by SpriteAnim_Step; bit 1: stepped by sub_14037F8AC; bits 3..4: skip. |
| <a id="animation_id"></a>`0x4` | animation_id | `int32` | V | Script index. |
| <a id="layer"></a>`0x8` | layer | `int32` | V | Ordering layer. |
| <a id="frame"></a>`0xC` | frame | `int32` | V | Current frame. |
| <a id="ticks"></a>`0x10` | ticks | `int32` | V | Tick counter of the frame. |
| <a id="palette_row"></a>`0x14` | palette_row | `int32` | V | Palette override: 0 = the cell's own, n selects palette (n - 1) x 16. |
| <a id="x"></a>`0x18` | x | `int32` | V | Screen x. |
| <a id="y"></a>`0x1C` | y | `int32` | V | Screen y. |
| <a id="rgb"></a>`0x20` | rgb | `uint8[3]` | V | Colour modulation. |

## Behavior

- V: read by SceneLoop_Run and SpriteAnim_Step.

## Referenced by

- Read by: [SpriteAnim_Step](../functions/SpriteAnim_Step.md)

## Open questions

None recorded.
