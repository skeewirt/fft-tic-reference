# EffectCb_WavyScrollGrid16x8

- **Address:** `0x140350250`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_WavyScrollGrid16x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a 16 by 8 grid of scrolling textured quads whose corner positions are displaced by moving sine waves, giving a rippling, wavy texture overlay.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 47200 bytes: 2 x 128 sprite records of 184 bytes, each initialised (type 42, flag 31488, colour words -1, blend from emitter +96, the second buffer copied from the first). Scroll start comes from emitter +40/+42 (+1 or +3 for effects 230, 453 and 456); wave accumulators (buffer +47112, +47128, +47144, +47160) are zeroed.
- V (state 2): advances the texture scroll (speed emitter +112/+116 along angle +66/+72, wrap by size +188/+190 / 2). Builds two wave tables in the global scratch (g_MoveRangeScratch and dword_141882604): a 17 by 9 lattice of x offsets and a 9 by 17 lattice of y offsets, each point at 48 units per cell plus a sine of an advancing phase times an amplitude (emitter +120..+136 for x, +144..+164 for y; frequencies are computed as 0x20000 / value). Phase and frequency are advanced on step bit 4 by emitter +52..+60 and +76..+84. Writes each quad's four corner x/y words from the lattice and its UV and colour (curves times tbl_EaseCurvesSetE rows, selected by emitter +98) then calls EffectNxd_SpriteKindA and links each in the ordering table by emitter depth (+104, clamped 4..383, or 382/1 in the special mode).
- V (state 3): two-call delayed free (flag at buffer +47196).
- V: 128 sprite quads per buffer with EffectNxd_SpriteKindA; ordering table qword_140DE2BC8+1769640.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_140350250). Callback ids: 11, 13, 30, 39, 40, 64, 133, 144. Texture-grid family with EffectCb_ScrollGrid6x4, EffectCb_ScrollGrid2x2, EffectCb_ScrollGrid16x8; this one adds the wavy lattice.

## Open questions

? The meaning of the +120..+164 frequency and amplitude pairs per axis is inferred; no data was checked.
