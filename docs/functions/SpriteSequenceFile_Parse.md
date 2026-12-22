# SpriteSequenceFile_Parse

- **Address:** `0x14026E2C0`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `unsigned int SpriteSequenceFile_Parse(SpriteSequenceTable *table, const uint8_t *file)`
- **Callers:** SpriteLook_LoadStep, CharaPalette_ReloadForShape
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads one file of unit sprite sequences into a sequence table: two header words and 256 script pointers.

## Behavior

- V: table +0 = the file's word at +0 (the first sequence of the attack page), table +4 = its word at +2; pointer n at table +8 + 8 n = the data buffer + the file's offset n (u32 at +4 + 4 n), or 0 when the offset is 0xFFFFFFFF.
- V: the script data (length word at +1028, bytes from +1030) is copied to the data buffer whose end is qword_140CF8730; the end moves on by the length, which is returned.

## Referenced by

- Called by: [SpriteLook_LoadStep](SpriteLook_LoadStep.md)
- Observed behaviours: [UnitSpritesTakeTheirTablesByTwoKindNumbers](../behaviors/UnitSpritesTakeTheirTablesByTwoKindNumbers.md)

## Notes

Our name (IDB: sub_14026E2C0). The menus never call it: their figures play the rows of nxd.CharAnimSeq0..7.

## Open questions

None recorded.
