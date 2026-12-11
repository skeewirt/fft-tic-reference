# PostEffectRowValuesReachTheShadersAsPixelConstants

- **Kind:** observed behaviour
- **Scope:** engine (post effects)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [PostEffectDof_LoadRow](../functions/PostEffectDof_LoadRow.md), [PostEffectDof_Apply](../functions/PostEffectDof_Apply.md), [PostEffectDepthLut_Load](../functions/PostEffectDepthLut_Load.md), [CharaRenderer_DofBlurPass](../functions/CharaRenderer_DofBlurPass.md), [CharaRenderer_DofCocAndCompositePass](../functions/CharaRenderer_DofCocAndCompositePass.md), [CharaRenderer_GlareChain](../functions/CharaRenderer_GlareChain.md), [EventCharaSprite_SetTable256Entry](../functions/EventCharaSprite_SetTable256Entry.md), [PostEffectGlare_Step](../functions/PostEffectGlare_Step.md), [GlareChain_Rebuild](../functions/GlareChain_Rebuild.md), [PostEffectBlock](../structs/PostEffectBlock.md), [PostEffectDepthLutBlock](../structs/PostEffectDepthLutBlock.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Where the columns of the PostEffectDOF, PostEffectDepthLUT and PostEffectGlare rows end up: pixel constants of the depth-of-field, circle-of-confusion, composite, glare bright and glare blur passes.

## Behavior

- V: PostEffectDOF near_range (+8) and far_range (+0x0C) are offsets from the focus distance (renderer +0x0FF0): near = focus + value, far = focus - value; they are the first two of the four floats uploaded as pixel constants 0..3 of the depth-of-field shader. The columns at +0x10 and +0x14 are copied raw into constants 2 and 3. blur_span (+0x18) is read as its low byte, kept as an integer and uploaded as a float constant to the Gaussian blur pass (shader 1026).
- V: the circle-of-confusion pass (shader 1029) uploads the depth-of-field block as constants 0..3 and then replaces constant 2 with (PostEffectDepthLUT coc_delta_high) minus (coc_delta_low).
- V: the six other PostEffectDepthLUT floats (+0x10..+0x24, among them one that is written as constant 22) are doubled, multiplied by twice a renderer scale and uploaded as constants of the composite pass (shader 1030).
- V: the PostEffectGlare row's +0x14, +0x10, +0x0C and +0x08 go, in that order, to the four target glare floats: [0] feeds constant 3 of the blur pass (shader 1036), [1] (column chain_spread) feeds the per-level offset (x 0.25) of the sixteen-level glare chain, [2] and [3] are constants 2 and 1 of the bright pass (shader 1035; constant 0 is 1.0).
- V: shader ids registered for these passes: 1026 Gaussian blur, 1027 depth of field, 1028 circular filter, 1029 circle of confusion, 1030 composite, 1031 edge-bleeding blur, 1032 split, 1033 post effect, 1035 glare bright, 1036 glare blur.

## Open questions

? what constants 2 and 3 of the depth-of-field shader and the composite constants do inside their shaders.
