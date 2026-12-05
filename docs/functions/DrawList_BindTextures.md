# DrawList_BindTextures

- **Address:** `0x1403CE890`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void DrawList_BindTextures(Renderer *renderer, bool four, int tex0, int tex1, int tex2, int tex3, int s0, int s1, int s2, int s3)`
- **Callers:** DrawList_Submit
- **Callees:** DrawList_SetSamplerFilter

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds a draw record's textures (one, or four) and sets each one's sampler setting.

## Behavior

- V: a handle of -1 becomes texture 1. With the second argument set, all four textures are bound from g_TextureTable to the renderer's four texture slots (renderer +1186..+1192); otherwise only the first, and the other three are cleared.
- V: then DrawList_SetSamplerFilter(renderer, n, s_n) for slots 0..3 (s1 and s2 are 0 when only one texture is bound).

## State touched

- Calls: [DrawList_SetSamplerFilter](DrawList_SetSamplerFilter.md)

## Referenced by

- Called by: [DrawList_Submit](DrawList_Submit.md)

## Notes

Name is ours (was sub_1403CE890).

## Open questions

None recorded.
