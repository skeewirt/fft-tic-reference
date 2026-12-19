# g_EffectSpriteTables

- **Kind:** global
- **Address:** `0x140D35B50`
- **Type:** `uint8[6208]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tables of the effect sprite layers (a battle unit's layers 2 and 3, the slash streak of a swing): a frame table (4160 bytes: 32 type-base words, then 512 frame pointers; HeldItemFrames_Parse from fftpack/unit/battle_eff1_shp.bin) and at +4160 (0x140D36B90) a sequence table (256 pointers; HeldItemSequences_Parse from battle_eff1_seq.bin). SceneUnit_BuildFromQueueEntry points layers 2 and 3 of every unit at the two, in mode 2 (page 8). Filled when a battle loads.

## Referenced by

- Observed behaviours: [EffectLayersPlayTheEffectFileSequences](../behaviors/EffectLayersPlayTheEffectFileSequences.md)

## Open questions

None recorded.
