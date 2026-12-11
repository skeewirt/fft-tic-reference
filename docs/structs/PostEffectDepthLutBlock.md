# PostEffectDepthLutBlock

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 104 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The depth-lookup block of the renderer's post-effect state (renderer +0x1020): current, start and target rows of eight floats and the transition timer. The target row is filled from a PostEffectDepthLUT row.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="current"></a>`0x0` | current | `float[8]` | V | The values the depth-of-field passes read each frame. |
| <a id="start"></a>`0x20` | start | `float[8]` | V | Values the transition blends from. |
| <a id="target"></a>`0x40` | target | `float[8]` | V | Values the transition blends to: [0] row +0x10, [1] row +0x14, [2] row +0x18, [3] row +0x1C, [4] row +0x20, [5] row +0x24, [6] row +0x08 (tint_depth_high), [7] row +0x0C (tint_depth_low) (PostEffectDepthLut_Load). |
| <a id="elapsed"></a>`0x60` | elapsed | `float` | V | Seconds into the transition. |
| <a id="duration"></a>`0x64` | duration | `float` | V | Transition length in seconds; a negative value means no transition is running. |

## Behavior

- V: PostEffectDepthLut_Step blends start toward target by elapsed / duration into current and snaps to the target at the end.
- V: the depth-of-field passes read the current row: [6] minus [7] becomes pixel constant 2 of the circle-of-confusion pass (CharaRenderer_DofCocAndCompositePass); [0..5] are doubled, multiplied by twice a renderer scale and uploaded as constants of the composite pass.

## Referenced by

- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Offsets are relative to the block. The glare, depth-of-field and colour-lookup blocks of the same renderer are in PostEffectBlock.

## Open questions

? what each composite constant does inside the depth-of-field composite shader (only their positions are established).
