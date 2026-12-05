# EffectCb_ScrollGrid16x8

- **Address:** `0x1403585D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ScrollGrid16x8(short ctx, int slot, int emitter)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a 16 by 8 grid of 128 sprite quads showing a scrolling texture window with edge-shaded colour.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): allocates 47136 bytes (2 x 128 sprite records of 184 bytes; 8 rows by 16 columns, 32 pixel steps, columns from x 101, rows from y 32); sets scroll start from emitter +40/+42 plus 0, 1 or 3 depending on g_CurrentEffectNumber (230 gives +1, a list of numbers gives +3); state 2.
- V (state 2): same scroll integration as EffectCb_ScrollGrid6x4 (speed from +112/+116, angle +66/+72, wrap by +188/+190 / 2), colour curves from +36, 128 default; for each of the 8 rows and 16 columns writes UV and edge-shaded colours using the 9-int-stride rows at image-base+1866540 (indexed by emitter +98), calls EffectNxd_SpriteKindA, links into the ordering table at depth +104 (clamped 4..383, 1 in the special mode). Toggles the buffer.
- V (state 3): two-call delayed free (flag at buffer +47132).
- V: 128 quads per buffer through EffectNxd_SpriteKindA.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_1403585D4). Callback ids: 62, 173, 174, 177, 180, 183, 186. Same design as EffectCb_ScrollGrid6x4 (6 by 4) and EffectCb_ScrollGrid2x2 (2 by 2); it differs in grid size and edge-shading table.

## Open questions

? The exact effect numbers that choose the +3 offset were not enumerated (derived from a subtraction chain).
