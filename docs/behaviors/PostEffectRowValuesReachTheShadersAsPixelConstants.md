# PostEffectRowValuesReachTheShadersAsPixelConstants

- **Kind:** observed behaviour
- **Scope:** engine (post effects)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [PostEffectDof_LoadRow](../functions/PostEffectDof_LoadRow.md), [PostEffectDof_Apply](../functions/PostEffectDof_Apply.md), [PostEffectDepthLut_Load](../functions/PostEffectDepthLut_Load.md), [CharaRenderer_DofBlurPass](../functions/CharaRenderer_DofBlurPass.md), [CharaRenderer_DofCocAndCompositePass](../functions/CharaRenderer_DofCocAndCompositePass.md), [CharaRenderer_GlareChain](../functions/CharaRenderer_GlareChain.md), [EventCharaSprite_SetTable256Entry](../functions/EventCharaSprite_SetTable256Entry.md), [PostEffectGlare_Step](../functions/PostEffectGlare_Step.md), [GlareChain_Rebuild](../functions/GlareChain_Rebuild.md), [PostEffectBlock](../structs/PostEffectBlock.md), [PostEffectDepthLutBlock](../structs/PostEffectDepthLutBlock.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Where the columns of the PostEffectDOF, PostEffectDepthLUT and PostEffectGlare rows end up: pixel constants of the depth-of-field, circle-of-confusion, composite, glare bright and glare blur passes.

## Behavior

- V: PostEffectDOF near_range (+8) and far_range (+0x0C) are offsets from the focus distance (renderer +0x0FF0): near = focus + value, far = focus - value; they are the first two of the four floats uploaded as pixel constants 0..3 of the depth-of-field shader. near_blur_rate (+0x10) and far_blur_rate (+0x14) are copied raw into constants 2 and 3 (cb0[0].z / cb0[0].w): the DOF shader's blur is (depth - near bound) x near_blur_rate past the near bound and (far bound - depth) x far_blur_rate short of the far bound, 0 between. blur_span (+0x18) is read as its low byte, kept as an integer and uploaded as a float constant to the Gaussian blur pass (shader 1026).
- V: the circle-of-confusion pass (shader 1029) uploads the depth-of-field block as constants 0..3 and then writes PostEffectDepthLUT tint_depth_high as constant 20 and (tint_depth_high minus tint_depth_low) as constant 21; the shader writes z = saturate((tint_depth_high - depth) / that difference) for a depth below tint_depth_high, else 0.
- V: the six other PostEffectDepthLUT floats are two tints: high_tint_r/g/b (+0x10..+0x18) go to constants 1..3 and low_tint_r/g/b (+0x1C..+0x24) to constants 20..22, each as 2 x value x the renderer's channel scale; the composite pass (shader 1030) outputs colour x lerp(high tint, low tint, z).
- V: the PostEffectGlare row's +0x14, +0x10, +0x0C and +0x08 go, in that order, to the four target glare floats: [0] feeds constant 3 of the blur pass (shader 1036), [1] (column chain_spread) feeds the per-level offset (x 0.25) of the sixteen-level glare chain, [2] and [3] are constants 2 and 1 of the bright pass (shader 1035; constant 0 is 1.0). Inside the shaders: the bright pass keeps luminance (Rec. 709) above bright_threshold (+0x08) x constant 0 up to bright_cap (+0x0C) x constant 0, and the blur pass turns blur_radius (+0x14) into an integer kernel index 0..100.
- V: shader ids registered for these passes: 1026 Gaussian blur, 1027 depth of field, 1028 circular filter, 1029 circle of confusion, 1030 composite, 1031 edge-bleeding blur, 1032 split, 1033 post effect, 1035 glare bright, 1036 glare blur.

## Open questions

None recorded.
