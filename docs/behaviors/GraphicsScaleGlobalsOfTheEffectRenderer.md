# GraphicsScaleGlobalsOfTheEffectRenderer

- **Kind:** observed behaviour
- **Scope:** engine (effect and map depth scales)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [EffectNxd_LoadRow](../functions/EffectNxd_LoadRow.md), [g_EffectDepthScale](../globals/g_EffectDepthScale.md), [g_MapEffectDepthScale](../globals/g_MapEffectDepthScale.md), [g_ThirdDepthScale](../globals/g_ThirdDepthScale.md), [g_ProjectionFarTerm](../globals/g_ProjectionFarTerm.md), [g_ProjectionHalfTerm](../globals/g_ProjectionHalfTerm.md), [g_GraphicsScaleFactor](../globals/g_GraphicsScaleFactor.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The globals through which an effect's depth range scale and the map row's scale reach the projection.

## Behavior

- V: g_EffectDepthScale is the playing effect's RefinedVFXTexture depth_range_scale (-1.0 when none); g_MapEffectDepthScale is the map row's float +0x20.
- V: g_ThirdDepthScale is reset to -1.0 by sub_1401EB530 and set by sub_1401F89F4 from its argument +0xC.
- V: g_GraphicsScaleFactor is 1.0 by default (sub_140273D78 writes it); g_ProjectionFarTerm = 4096 x s (default 4096.0 from Video_RefreshState) and g_ProjectionHalfTerm = 2048 x s.
- I: that the first is the projection's far term.

## Open questions

? what the globals size beyond the writes and reads listed.
