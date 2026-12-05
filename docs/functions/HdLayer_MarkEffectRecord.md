# HdLayer_MarkEffectRecord

- **Address:** `0x14041EA74`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void HdLayer_MarkEffectRecord(void *record, int a2, int a3)`
- **Callers:** HdLayer_BuildTextures
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears an effect draw record's +24 and marks +20 when the refined effect texture flag applies.

## Behavior

- V: draw record (152 bytes) +24 = 0; when the third argument is 0, or renderer byte +148508 is set (that byte is the RefinedVFXTexture column +0x1A, stored by EffectNxd_LoadRow, so the column number is not in this body), and dword_142E80200 == 1: record +20 = 1.

## State touched

- Reads: [g_VfxDrawMarkGate](../globals/g_VfxDrawMarkGate.md)

## Notes

dword_142E80200 is 1 from VideoState_InitDefaults and never written again, so the gate is on in practice. Nothing was found that reads record +20 (the notes' open item).

## Open questions

? the reader of record +20.
