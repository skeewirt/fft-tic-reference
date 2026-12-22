# HeldItemFrames_Parse

- **Address:** `0x14026E65C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `uint32_t HeldItemFrames_Parse(uint8_t *table, const uint8_t *file)`
- **Callers:** sub_14026F698 (the look loader)
- **Callees:** (none)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a held-item frame file (format HeldItemFrameFile) into the 6,208-byte table EquipSprite_BuildPieces reads: 32 type bases, then 512 frame pointers.

## Behavior

- V: copies the 32 little-endian words at file +4 to table +0 (the first frame of each animation type).
- V: for each of the 512 dwords at file +68 stores, at table +64 + 8 k, the frame buffer's current end (qword_140CE3258) plus that dword: a pointer to frame k.
- V: copies the frame data (its length is the word at file +2116, the data follows at +2118) to the frame buffer's end, moves the end past it and returns the length.

## Referenced by

- Called by: [SpriteLook_LoadStep](SpriteLook_LoadStep.md)
- Observed behaviours: [EffectLayersPlayTheEffectFileSequences](../behaviors/EffectLayersPlayTheEffectFileSequences.md)
- Reads file formats: [HeldItemFrameFile](../formats/HeldItemFrameFile.md)

## Notes

Our name. Format: HeldItemFrameFile. EquipSprite_BuildPieces reads table +2 x type and table +64 + 8 x frame.

## Open questions

? what file +0 holds (0 in both stock files).
