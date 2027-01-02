# PermanentVfx_InitTables

- **Address:** `0x1403107EC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void PermanentVfx_InitTables(void)`
- **Callers:** sub_140210AF0
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, EffectCamera_Reset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the permanent-effect tables and copies the 22 draw-flag words of RefinedPermanentVFX into the renderer.

## Behavior

- V: allocates three global tables (32 entries of 488 bytes, 15 of 96, 17 of 24).
- V: for i = 0..21 fetches the RefinedPermanentVFX row (nxd 321) i and copies its dword +8 (column draw_flags, 0x1403109C0) to g_CharaRenderer + 148416 + 4 x i.
- V: the flag array is read by sub_140310CE4 (a byte, stored into the effect sprite record byte +96 by that consumer, in its own body), by sub_140311CB0 (a dword, stored into the sprite record dword +68 by that consumer, in its own body) and by EffectObject_BuildFrameQuad. V (corrected 2026-12-23): the value is a key of nxd.DepthBias, not a set of flags: DrawList_Submit takes the bias of that row for the quad (EffectNxd_DepthBiasFloat). Stock values 1, 3, 6 and 7 (biases 0, -240, -120 and -55).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [EffectCamera_Reset](EffectCamera_Reset.md)

## Referenced by

- Observed behaviours: [PermanentVfxDrawFlags](../behaviors/PermanentVfxDrawFlags.md)

## Notes

Name is ours. Reads RefinedPermanentVFX +8; writes g_CharaRenderer + 148416..148500.

## Open questions

? which sprite property each of the three bits selects in the two effect builders.
