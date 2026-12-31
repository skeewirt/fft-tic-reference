# EffectCb_ScrollGrid2x2

- **Address:** `0x14035D5F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_ScrollGrid2x2(short ctx, int slot, int emitter)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws a flat grid of 2 by 2 textured quads over the whole picture, each showing the same scrolling part of the texture, with a brightness from top to bottom.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V: every place below is the emitter record's own (format EffectEmitters); the code reads them 20 bytes further from its base (record +76 is +96 there).
- V (state 1): allocates 1600 bytes (2 x 4 sprite records of 184 bytes); the cells are 187 wide and 128 high from x 69, y 0; blend as EffectCb_ScrollGrid6x4; the picture's corner from +20 / +22, 3 further in both for effects 452, 481 and 482. Every place it reads and the arithmetic: behavior EffectShapesDrawnOnThePicture.
- V (state 2): on a step's first frame the picture's place moves by record +92..+96 along the angle +46..+52 and wraps at half of +168 / +170; the colours are the record's three colour curves when flags bit 0x40 is set, else 128, times the brightness row +78 of tbl_EaseCurvesSetH (3 values) (one value for each row corner). Links the quads in the ordering table at the depth +84 (held in 4..383; 1 with the free view, which is always on in a battle). After the step's last frame the age counter goes up by one; the buffers swap.
- V (state 3): two-call delayed free (flag at buffer +1596).

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnOnThePicture](../behaviors/EffectShapesDrawnOnThePicture.md)

## Notes

Name is ours (was sub_14035D5F0). Callback ids: 130, 193, 194.

## Open questions

None recorded.
