# EffectCb_SpiralOverlay

- **Address:** `0x14034CC14`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SpiralOverlay(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a screen-space four-fold symmetric spiral or tunnel of 80 scrolling textured quads (20 rings, each copied four times at 90 degree steps) with animated radius, twist, scroll and colour.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees old buffer, allocates 29592 bytes, initialises 2 x 80 sprite records of 184 bytes (type 42, flag 31488, value 60 or 62 depending on bit 2 of emitter word +96, flag word from +96 bits 0-1), zeroes the header counters, copies the texture position from emitter words +204/+206 into buffer +29580/+29582 (a few effect numbers, 65, 77 and 384+ range, get +1 or +3 adjustments; two special values are replaced by constants).
- V (state 2): blends many start/end pairs with curve rows (ring radius +52..+58, radius growth +112..+116 and +120..+132, twist angle +88..+92 and +176..+182, scroll +144..+160, centre +40..+50, rotation +64..+72 and +76..+84, +200..+202). Builds a table in the global scratch (dword_1418826xx / g_MoveRangeScratch) of 20 rings of four points at 90 degree angle steps. Scrolls the texture position (buffer +29568/+29572 wrap against emitter size +188/+190 / 2). Colour is taken from three curve values (emitter +36 nibbles) or 128 if flag 0x40 of +26 is clear, combined with tbl_EaseCurvesSetB and dword_14071EB24 rows. For every ring it writes four sprite records, each the same template with the ring points added or subtracted with x/y swapped (a 90 degree rotation), then calls EffectNxd_SpriteKindA and links them in the ordering table at the depth taken from emitter +104 (limited to 4..383, 382 or 1 in the special mode).
- V (state 3): two-call delayed free using the flag at buffer +29588.
- V: 160 sprite records (two buffers of 80 quads) through EffectNxd_SpriteKindA, linked in the ordering table at qword_140DE2BC8+1769640 by emitter depth.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_14034CC14). Callback ids: 3, 10, 12, 17, 24, 35, 58, 59, 65, 69, 71, 75, 77, 107, 116, 117, 132, 137, 151, 154, 157, 163, 166. EffectCb_SpiralAtUnit is the same mesh generator in a variant that places the spiral at the screen position of an anchored scene object (SceneObject_FindBySlot) instead of a fixed emitter position.

## Open questions

? Which actual effects use the spiral shape is not checked. Several magic constants for specific effect numbers (+59 shifts) were not interpreted.
