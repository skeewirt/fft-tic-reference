# OpeningSpriteScript

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An opening sprite animation script: a frame count and a list of frames, each a cell group index and a hold time.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="frame_count"></a>`0x0` | frame_count | `uint32` | V | Number of frames; after the last frame the script wraps to frame 0. |
| <a id="frames"></a>`0x4` | frames | `uint32[frame_count]` | V | Each frame: low 16 bits the cell group index into the language's 26-slot set, high 16 bits the ticks to hold it. 0xFFFF holds for ever (the advance loop stops on it); 0 skips the frame at once. |

## Behavior

- V: SpriteAnim_Step is the only reader. Reached by exe.ui.sprite_anim_scripts (18 pointers at 0x140699730).
- M: stock data: 18 scripts; 14 are one frame with 0xFFFF (still images), 2 of 10 frames ending in 0xFFFF (one-shot, ids 1 and 11), 2 of 6 frames that loop (ids 2 and 12); the largest group index is 25.

## Referenced by

- Read by: [SpriteAnim_Step](../functions/SpriteAnim_Step.md)

## Notes

Pool 0x140699C88..0x140699C90 and 0x140699D50..0x140699E58. The widget animation scripts use the same format (WidgetFrameSet ids).

## Open questions

None recorded.
