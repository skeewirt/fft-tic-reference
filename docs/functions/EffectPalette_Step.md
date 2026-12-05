# EffectPalette_Step

- **Address:** `0x140315620`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectPalette_Step(void)`
- **Callers:** EffectSequence_Run (slot 18 of the effect sequence handler table (0x140682F30))
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sequence kind 18 handler: a full screen palette effect that starts from six seed colours.

## Behavior

- V: state 1 clears the effect's sprite records and writes the six seed colours of EffectPaletteSeeds, packed as r | g << 5 | (b | 0x20) << 10 into 16-bit colour words with no masking of the bytes (bit 15 is always set; bits 5..7 of r spill into word bits 5..7, bits 5..7 of g into bits 10..12, bits 6..7 of b are cut off), twice into the live palette (12 words); the packing is in the behaviour EffectPaletteSeedPacking.
- V: state 2 steps the palette using words of the entry; the kind's parameter word is read from EffectKindRecords (+2).
- ?: the states after the first were not decoded.

## Referenced by

- Observed behaviours: [EffectPaletteSeedPacking](../behaviors/EffectPaletteSeedPacking.md)
- Reads tables: [EffectKindRecords](../tables/EffectKindRecords.md), [EffectPaletteSeeds](../tables/EffectPaletteSeeds.md)

## Notes

Name is ours.

## Open questions

None recorded.
