# EffectCb_ScrollGrid2x2

- **Address:** `0x14035D5F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ScrollGrid2x2(short ctx, int slot, int emitter)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a grid of 2 by 2 sprite quads showing a scrolling texture window with edge-shaded colour.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): allocates 1600 bytes: 2 buffers of 4 sprite records of 184 bytes (rows at y 128 and 256, columns from x 256 step 187), initialised like the others; scroll start = emitter +40/+42, plus 3 for effects 452, 481 and 482; state 2.
- V (state 2): scroll integration as in EffectCb_ScrollGrid6x4 (speed emitter +112/+116, angle +66/+72, wrap by +188/+190 / 2; curve index counter at buffer +1592), colour from three curves or 128, shading from the rows at image-base+1866744 indexed by emitter +98; for the 4 cells writes UVs and colours, calls EffectNxd_SpriteKindA and links in the ordering table (depth emitter +104, clamped 4..383). Toggles the buffer.
- V (state 3): two-call delayed free (flag at buffer +1596).
- V: 4 quads per buffer through EffectNxd_SpriteKindA.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_14035D5F0). Callback ids: 130, 193, 194. Texture-grid family: EffectCb_ScrollGrid6x4 (6 by 4), EffectCb_ScrollGrid16x8 (16 by 8).

## Open questions

? Preset cell coordinates are written in state 1; the screen area was not computed.
