# PostEffectBlock

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The post-effect renderer block at g_CharaRenderer +148512: current, start and target values of the glare, colour lookup, depth lookup and depth-of-field effects that the map variation and event rows drive. Offsets are relative to the block.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="glare_current"></a>`0xF10` | glare_current | `float[4]` | V | Current glare floats (+3856); uploaded to shader 1036 by CharaRenderer_GlareChain (0x1400D1018). Interpolated toward the target by sub_1400D234C. |
| <a id="glare_start"></a>`0xF20` | glare_start | `float[4]` | V | Glare start values (+3872). |
| <a id="glare_target"></a>`0xF30` | glare_target | `float[4]` | V | Glare target values (+3888): row +0x14, +0x10, +0xC, +8 of the PostEffectGlare row, in that order. |
| <a id="glare_seconds"></a>`0xF44` | glare_seconds | `float` | V | Glare transition time in seconds (+3908); -1 = none. |
| <a id="dof_values"></a>`0xF80` | dof_values | `float[4] + int32` | V | Depth-of-field row values [992..995] and integer [996] (+3968..+3996); the key at [997]. Written by PostEffectDof_LoadRow. |
| <a id="dof_working"></a>`0xF50` | dof_working | `float[4] + int32` | V | Interpolated near / far block (+3920..+3936) built by PostEffectDof_Apply and sub_1400D2124. |
| <a id="focus_distance"></a>`0xFF0` | focus_distance | `float` | V | Focus distance fed into the DOF range (+4080), from the Map row. |
| <a id="dof_elapsed"></a>`0xFF4` | dof_elapsed | `float` | V | DOF transition elapsed (+4084). |
| <a id="dof_duration"></a>`0xFF8` | dof_duration | `float` | V | DOF transition duration (+4088). |
| <a id="dof_active_normal"></a>`0x1014` | dof_active_normal | `uint8` | V | DOF active flag, normal (+4116). |
| <a id="dof_active_event"></a>`0x1015` | dof_active_event | `uint8` | V | DOF active flag, event script (+4117). |
| <a id="depth_lut_current"></a>`0x1020` | depth_lut_current | `float[8]` | V | Current depth lookup floats (+4128..+4155); start copy at +8..+15 and target at +16..+23 of the same block (two four-float rows), interpolated by sub_1400CE8B4. |
| <a id="lut_colour"></a>`0x1088` | lut_colour | `float[3] x 3 + 2` | V | Colour lookup block (+4232..+4264): current colour [0..2], start [3..5], target [6..8], elapsed [9], duration [10]; target filled from the PostEffectLUT row +8, +0xC, +0x10; interpolated by sub_1400D2414. |

## Behavior

- V: MapRenderer_ApplyVariationEffects stores the four row keys at +4320 (DOF), +4324 (glare), +4332 (LUT) and +4328 (depth LUT).

## Referenced by

- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Partial block: only the fields the loaders and interpolators touch. The size is not given because the block is a sub-object of the renderer.

## Open questions

? the per-field meaning inside the glare, depth-lookup and DOF floats (only the colour lookup triple is proven a colour).
