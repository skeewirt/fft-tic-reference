# PostEffectDepthLut_Step

- **Address:** `0x1400CE8B4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PostEffectDepthLut_Step(float *block, void *timer)`
- **Callers:** sub_1400D4EC8 (0x1400D5032)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Advances the depth-lookup block's transition: blends its start values toward its target values by elapsed / duration and snaps to the target when the time is up.

## Behavior

- V: duration is block +0x64 (a negative value means no transition and nothing is done); elapsed (+0x60) grows by (integer step count at timer +8) x (double at timer +32) / 300000.0.
- V: while elapsed / duration is below 1 each of the eight floats of the current row is (1 - t) x start + t x target, start at +0x20..+0x3C and target at +0x40..+0x5C.
- V: at or past 1 the target row is copied into the current row (and, in the same copy, the start row) and the duration is set to -1.

## Referenced by

- Called by: [CharaRenderer_UpdatePostEffects](CharaRenderer_UpdatePostEffects.md)

## Notes

Name is ours (IDB: sub_1400CE8B4). The block is the depth-lookup part of the post-effect block (PostEffectBlock, +0x1020 in the renderer); its target row is filled by PostEffectDepthLut_Load.

## Open questions

None recorded.
