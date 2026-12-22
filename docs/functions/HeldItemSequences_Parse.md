# HeldItemSequences_Parse

- **Address:** `0x14026E3B8`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `uint32_t HeldItemSequences_Parse(uint64_t *table, const uint8_t *file)`
- **Callers:** sub_14026F698 (the look loader)
- **Callees:** (none)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a held-item or effect sequence file (format HeldItemSequenceFile) into the 256-pointer sequence table EquipSprite_BuildPieces reads.

## Behavior

- V: for each of the 256 dwords at file +4 stores, at table + 8 k, the sequence buffer's current end (qword_140CF8730) plus that dword: a pointer to sequence k. An offset of 0xFFFFFFFF (no sequence) becomes that end plus 0xFFFFFFFF, not -1, so EquipSprite_BuildPieces' test for -1 never meets a missing sequence.
- V: copies the sequence data (its length is the word after the offsets, at file +1028; the data follows at +1030) to the buffer's end, moves the end past it and returns the length.
- V: the look loader (sub_14026F698) calls it for the two held-item sequence files into the sequence tables of g_HeldItemSpriteTables (state 3) and for the effect sequence file into the one of g_EffectSpriteTables (state 5).

## Referenced by

- Called by: [SpriteLook_LoadStep](SpriteLook_LoadStep.md)
- Observed behaviours: [EffectLayersPlayTheEffectFileSequences](../behaviors/EffectLayersPlayTheEffectFileSequences.md)
- Reads file formats: [HeldItemSequenceFile](../formats/HeldItemSequenceFile.md)

## Notes

Our name. Format: HeldItemSequenceFile. The stock effect sequence file (fftpack/unit/battle_eff1_seq.bin) holds sequences 0..25 only.

## Open questions

None recorded.
