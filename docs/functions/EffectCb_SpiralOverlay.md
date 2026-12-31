# EffectCb_SpiralOverlay

- **Address:** `0x14034CC14`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SpiralOverlay(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a flat spiral on the picture: 6 rings of 16 points, 5 bands of 16 textured quads between them, with radius, twist, centre, scroll and colour from the emitter record.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V: every place below is the emitter record's own (format EffectEmitters); the code reads them 20 bytes further from its base (record +76 is +96 there).
- V (state 1): allocates 29592 bytes (2 x 80 sprite records of 184 bytes), the blend mode from record +76 bits 0-1, opaque when its bit 2 is set; the picture's corner from +184 / +186 (one further in both for effects 65 and 77, two special corners of a few effects replaced).
- V (state 2): works out four neighbouring points of each of the 6 rings, a sixteenth of a turn apart, and draws each band's four quads four times, turned by a quarter turn (x and y swapped with signs). Every place it reads and the arithmetic: behavior EffectShapesDrawnOnThePicture.
- V (state 2): 59 is added to the centre's x for effects 4, 33, 35, 65, 70, 77, 176, 193, 233, 240, 241, 242, 245, 384, 408, 409, 453, 454, 461, 462, 463, 465 and 466 (128, the middle of a picture 256 wide, becomes 187, the middle of 374); then 69 for every effect.
- V (state 2): changes the record itself for five effects: the start radius +32 from 52 to 60 for effects 33 and 35; +32 and +34 to 40 for effects 384 (from 8, 8) and 409 (from 1, 1 with +36 not 0).
- V (state 2): colours from the three curves or 128, times the brightness row +78 of tbl_EaseCurvesSetB (6 values, one a ring). Depth +84, held in 4..383; with the free view (always on in a battle) 382 when it is 256 or more, else 1.
- V (state 3): two-call delayed free using the flag at buffer +29588.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnOnThePicture](../behaviors/EffectShapesDrawnOnThePicture.md)

## Notes

Name is ours (was sub_14034CC14). Callback ids: 3, 10, 12, 17, 24, 35, 58, 59, 65, 69, 71, 75, 77, 107, 116, 117, 132, 137, 151, 154, 157, 163, 166. EffectCb_SpiralAtUnit draws the same rings around a unit. Corrected 2026-12-31: 6 rings of 16 points, not 20 rings.

## Open questions

None recorded.
