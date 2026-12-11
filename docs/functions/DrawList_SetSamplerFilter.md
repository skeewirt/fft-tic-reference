# DrawList_SetSamplerFilter

- **Address:** `0x1403CCE74`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void DrawList_SetSamplerFilter(Renderer *renderer, int slot, int setting)`
- **Callers:** DrawList_Submit, DrawList_BindTextures, sub_1403CEB3C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes bits 6..9 of the sampler state word of one texture slot.

## Behavior

- V: the word is the render context's +5704 + 4 x (renderer word +1194 + 2 x slot). Setting 0 clears bits 6..9 (and with 0xFFFFFC3F); setting 1 clears them and sets 0x240 (bits 6 and 9); any other value leaves them. Bit 31 is cleared in every case.

## Referenced by

- Called by: [DrawList_ApplyStateRecord](DrawList_ApplyStateRecord.md), [DrawList_BindTextures](DrawList_BindTextures.md), [DrawList_Submit](DrawList_Submit.md)

## Notes

Name is ours (was sub_1403CCE74).

## Open questions

? what bits 6..9 select in the sampler the render thread builds from this word (likely the texture filter: not read).
