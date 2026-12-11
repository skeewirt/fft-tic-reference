# PostEffectGlare_Step

- **Address:** `0x1400D234C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PostEffectGlare_Step(float *block, void *timer)`
- **Callers:** sub_1400D4EC8 (0x1400D5023)
- **Callees:** GlareChain_Rebuild

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Advances the glare block's transition from its start values to its target values and rebuilds the glare chain when the spread value changed.

## Behavior

- V: duration is block +3908 (negative = none), elapsed block +3904, current floats +3856..+3868, start +3872, target +3888; elapsed grows by (integer step count at timer +8) x (double at timer +32) / 300000.0.
- V: when elapsed / duration reaches 1 (or the duration is below about 1.2e-7) the target is copied into the current floats and the duration is set to -1; otherwise each current float is blended between start and target.
- V: when the second current float (block +3860, the value the row column chain_spread feeds) differs from its value before the step, sub_1400D1CB8 is called to rebuild the chain.

## State touched

- Calls: [GlareChain_Rebuild](GlareChain_Rebuild.md)

## Referenced by

- Called by: [CharaRenderer_UpdatePostEffects](CharaRenderer_UpdatePostEffects.md)
- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Name is ours (IDB: sub_1400D234C). The row side of the glare block is loaded by EventCharaSprite_SetTable256Entry (a PostEffectGlare row).

## Open questions

None recorded.
