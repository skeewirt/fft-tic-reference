# EffectPaletteSeedPacking

- **Kind:** observed behaviour
- **Scope:** engine (effect palette seeds, 6 x 3 bytes)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EffectPalette_Step](../functions/EffectPalette_Step.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How EffectPalette_Step turns a seed colour (r, g, b bytes) into a 16-bit colour word: the bytes are not masked, so their upper bits spill into neighbouring channels.

## Behavior

- V: word = r | g << 5 | (b | 0x20) << 10 in a 16-bit register, one per seed; bit 15 is therefore always set.
- V: bits 5..7 of r land on word bits 5..7 (low bits of the green channel); bits 5..7 of g land on word bits 10..12 (low bits of the blue channel); bit 5 of b becomes bit 15 (already set) and bits 6..7 of b are shifted out of the word.
- V: the six words are written twice into the effect's palette block (12 words); EffectPalette_Step is the only reader of the table.

## Open questions

None recorded.
