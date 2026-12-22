# SpriteFrameFile_Parse

- **Address:** `0x14026E484`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `unsigned int SpriteFrameFile_Parse(SpriteFrameTable *table, const uint8_t *file)`
- **Callers:** CharaRender_InitTargets, SpriteLook_LoadStep, CharaPalette_ReloadForShape
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads one file of unit sprite frames into a frame table: the header words, 208 record pointers and 208 more for a unit standing in water.

## Behavior

- V: table +0 = the file's word at +4 (the first frame of the attack page), table +4 = its word at +6; pointer n at table +8 + 8 n = the data buffer + the file's offset n (u32 at +8 + 4 n), for 208 frames of the 256 offsets the file has.
- V: the record data (its length is the word at +1032, the bytes follow) is copied to the data buffer whose end is qword_140CE3258; the end moves on by the length.
- V: the file's first dword is where a second set of offsets starts. When it is 8 (the first set) the 208 water pointers at table +1672 are the same as the first; otherwise 208 offsets are read there, with a word and data of their own behind the 256th.
- V: returns the length of the last data copied.

## Referenced by

- Called by: [SpriteLook_LoadStep](SpriteLook_LoadStep.md)
- Observed behaviours: [UnitSpritesTakeTheirTablesByTwoKindNumbers](../behaviors/UnitSpritesTakeTheirTablesByTwoKindNumbers.md)

## Notes

Our name (IDB: sub_14026E484).

## Open questions

None recorded.
