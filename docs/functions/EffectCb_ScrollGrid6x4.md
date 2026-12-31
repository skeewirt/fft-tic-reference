# EffectCb_ScrollGrid6x4

- **Address:** `0x14034FB4C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ScrollGrid6x4(short ctx, int slot, int emitter)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a flat grid of 6 by 4 textured quads over the whole picture, each showing the same scrolling part of the texture, with a brightness from top to bottom.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V: every place below is the emitter record's own (format EffectEmitters); the code reads them 20 bytes further from its base (record +76 is +96 there).
- V (state 1): allocates 8960 bytes (2 x 24 sprite records of 184 bytes); the cells are 64 x 64 from x 69, y 0; the blend mode from record +76 bits 0-1, opaque when its bit 2 is set; the picture's corner from +20 / +22, always 3 further in both. Every place it reads and the arithmetic: behavior EffectShapesDrawnOnThePicture.
- V (state 2): on a step's first frame the picture's place moves by record +92..+96 along the angle +46..+52 and wraps at half of +168 / +170; the colours are the record's three colour curves when flags bit 0x40 is set, else 128, times the brightness row +78 of tbl_EaseCurvesSetD (5 values) (one value for each row corner). Links the quads in the ordering table at the depth +84 (held in 1..383; 1 with the free view, which is always on in a battle). After the step's last frame the age counter goes up by one; the buffers swap. Effect 242 gives every quad a picture of size 0.
- V (state 3): two-call delayed free (flag at buffer +8956).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnOnThePicture](../behaviors/EffectShapesDrawnOnThePicture.md)

## Notes

Name is ours (was sub_14034FB4C). Callback ids: 9, 15, 16, 20, 25, 26, 28, 31, 42, 57, 60, 63, 66, 68, 70, 73, 78, 90, 109, 110, 115, 121, 122, 138, 147, 149, 189. EffectCb_ScrollGrid2x2, EffectCb_ScrollGrid16x8 and EffectCb_WavyScrollGrid16x8 are the same design.

## Open questions

None recorded.
