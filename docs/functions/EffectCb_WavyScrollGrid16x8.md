# EffectCb_WavyScrollGrid16x8

- **Address:** `0x140350250`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_WavyScrollGrid16x8(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a flat grid of 16 by 8 textured quads, larger than the picture, whose corners are moved up and down and left and right by running sine waves.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V: every place below is the emitter record's own (format EffectEmitters); the code reads them 20 bytes further from its base (record +76 is +96 there).
- V (state 1): allocates 47200 bytes (2 x 128 sprite records of 184 bytes); blend as EffectCb_ScrollGrid6x4; the picture's corner from +20 / +22, 1 further in both for effect 230, 3 further for effects 453 and 456; the four phases of the waves start at 0.
- V (state 2): 17 x 9 corner points 48 apart from x -3, y -64, each moved by one wave in y and one in x. Every place it reads and the arithmetic: behavior EffectShapesDrawnOnThePicture.
- V (state 2): on a step's first frame the picture's place moves by record +92..+96 along the angle +46..+52 and wraps at half of +168 / +170; the colours are the record's three colour curves when flags bit 0x40 is set, else 128, times the brightness row +78 of tbl_EaseCurvesSetE (9 values) (one value for each row corner). Links the quads in the ordering table at the depth +84 (held in 4..383; with the free camera 382 when it is 256 or more, else 1). After the step's last frame the age counter goes up by one; the buffers swap. Effect 230 shows a picture one texel smaller each way.
- V (state 3): two-call delayed free (flag at buffer +47196).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnOnThePicture](../behaviors/EffectShapesDrawnOnThePicture.md)

## Notes

Name is ours (was sub_140350250). Callback ids: 11, 13, 30, 39, 40, 64, 133, 144.

## Open questions

None recorded.
