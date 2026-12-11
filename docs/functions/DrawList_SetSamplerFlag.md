# DrawList_SetSamplerFlag

- **Address:** `0x1403CCDCC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void DrawList_SetSamplerFlag(Renderer *renderer, int slot, int flag)`
- **Callers:** DrawList_ApplyStateRecord (0x1403CECD6), sub_1403CC8E0 (four call sites)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the low four bits of the sampler state word of one texture slot: 0xA for flag 0 and 0 for flag 1.

## Behavior

- V: the word is the render context's dword at +5704 + 4 x (renderer word +1194 + 2 x slot), in the calling thread's local storage block.
- V: flag 1 clears bits 0..3; flag 0 sets them to 0xA; any other value leaves them; bit 31 is cleared in every case (0x1403CCE3D..0x1403CCE59).
- V: DrawList_SetSamplerFilter writes bits 6..9 of the same word.
- V: the low four bits are AddressU (bits 0-1) and AddressV (bits 2-3), each the D3D address mode minus 1 (the sampler builder's decode): 0xA = clamp / clamp, 0 = wrap / wrap.

## Referenced by

- Called by: [DrawList_ApplyStateRecord](DrawList_ApplyStateRecord.md)

## Notes

Name is ours (IDB: sub_1403CCDCC). The caller passes (record dword != 0), so a non-zero first dword selects 0 and a zero dword selects 0xA.

## Open questions

None recorded.
