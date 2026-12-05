# EffectNxd_SpriteKindA

- **Address:** `0x1400D28E4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int EffectNxd_SpriteKindA(int kind, ..., int effect)`
- **Callers:** sub_140348924, sub_14034B9F0, sub_14034CC14, sub_14034DE90 and others
- **Callees:** sub_1400D2D30, EffectNxd_HasFlag24, sub_1400D2C74

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses an effect sprite's draw kind, then, when the effect has its own texture, its texture slot.

## Behavior

- V: calls EffectNxd_AdjustSpriteKind first, then, when the effect row's own_texture byte is set (EffectNxd_HasFlag24), EffectNxd_SelectPageTexture.

## State touched

- Calls: [EffectNxd_HasFlag24](EffectNxd_HasFlag24.md)

## Referenced by

- Called by: [EffectCb_ProfiledTubeMesh](EffectCb_ProfiledTubeMesh.md), [EffectCb_RibbonBurst4x16](EffectCb_RibbonBurst4x16.md), [EffectCb_RibbonBurst8x8](EffectCb_RibbonBurst8x8.md), [EffectCb_RibbonBurstWithHeads](EffectCb_RibbonBurstWithHeads.md), [EffectCb_RoundMesh16x8](EffectCb_RoundMesh16x8.md), [EffectCb_ScrollGrid16x8](EffectCb_ScrollGrid16x8.md), [EffectCb_ScrollGrid2x2](EffectCb_ScrollGrid2x2.md), [EffectCb_ScrollGrid6x4](EffectCb_ScrollGrid6x4.md), [EffectCb_SpiralAtUnit](EffectCb_SpiralAtUnit.md), [EffectCb_SpiralOverlay](EffectCb_SpiralOverlay.md), [EffectCb_SweptSurfaceMesh](EffectCb_SweptSurfaceMesh.md), [EffectCb_SweptSurfaceMeshHalf](EffectCb_SweptSurfaceMeshHalf.md), [EffectCb_TubeMesh8x8](EffectCb_TubeMesh8x8.md), [EffectCb_WavyScrollGrid16x8](EffectCb_WavyScrollGrid16x8.md)

## Notes

Name is ours.

## Open questions

None recorded.
