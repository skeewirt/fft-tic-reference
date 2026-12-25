# PaletteAnim_StepRecords

- **Address:** `0x14024FBD8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void PaletteAnim_StepRecords(void *a1)`
- **Callers:** SceneColourPair_WriteVertexColours
- **Callees:** ClutBank_CopyRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Steps the 32 animation records of a map (offset 27 of its resource file) each frame: pieces of the original picture that are copied over each other, and palette rows that go round.

## Behavior

- V: a record is 20 bytes (word_141149AB0): six 16-bit numbers (place, size, the place of the first picture), counters, the type at +14, the number of pictures at +15, the frames per picture at +17 and the running count.
- V: some types copy rectangles of the original texture page (a copy record is queued for the renderer), others a row of the second palettes (offset 28) with ClutBank_CopyRow; the type changes to a running one (128 to 130) and back. A type of 5 to 28 waits until an event starts it (the byte +19 is set to 0 at the load), the others run from the load.
- V (seen live 2026-12-16): with the records, palettes and texture pages of map 38 blanked the HD map looks the same: these pictures are not drawn with an HD model.
- V: at the end of a picture-copy record on an HD map it reads variable 39 (at 0x14024FDA2) and shows or hides mesh parts for some events: bit 0 of the byte at mesh set + 5764996 + 36 x part.

## State touched

- Calls: [ClutBank_CopyRow](ClutBank_CopyRow.md)

## Referenced by

- Observed behaviours: [HdDoorsOpenByEventNumber](../behaviors/HdDoorsOpenByEventNumber.md)

## Open questions

? the exact type by type behaviour (only read as far as needed).
