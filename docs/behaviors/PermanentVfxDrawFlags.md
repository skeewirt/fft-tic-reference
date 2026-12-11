# PermanentVfxDrawFlags

- **Kind:** observed behaviour
- **Scope:** engine (permanent effects)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [PermanentVfx_InitTables](../functions/PermanentVfx_InitTables.md), [EffectObject_BuildFrameQuad](../functions/EffectObject_BuildFrameQuad.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 22 RefinedPermanentVFX rows give each permanent effect a small draw-flag word that the effect sprite builders copy into every sprite record.

## Behavior

- V: PermanentVfx_InitTables copies the dword +8 of rows 0..21 to g_CharaRenderer + 148416 + 4 x i.
- V: two builders read it (a byte into sprite byte +96, a dword into sprite dword +68), and EffectObject_BuildFrameQuad reads it too.
- M: the stock values are 1, 3, 6 and 7, combinations of the bits 1, 2 and 4.

## Open questions

? which sprite property each bit selects.
