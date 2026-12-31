# EffectCb_SpiralAtUnit

- **Address:** `0x14035E5E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SpiralAtUnit(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, SceneObject_FindBySlot, sub_1400D2FA4, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the flat spiral of EffectCb_SpiralOverlay around the place of a unit on the picture.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V: every place below is the emitter record's own (format EffectEmitters); the code reads them 20 bytes further from its base (record +76 is +96 there).
- V (state 1): allocates 29592 bytes (2 x 80 sprite records); the picture's corner from record +184 / +186, 3 further in both for effects 467 to 472.
- V (state 2): the anchor point (EffectAnchor_GetPoint) plus the scene position of the anchor's unit (SceneObject_FindBySlot) is projected at every frame; the centre is that point plus the record's +20 / +22 pair. Neither 59 nor 69 is added.
- V (state 2): the rings, the twist, the drift of the centre, the scroll and the colours are those of EffectCb_SpiralOverlay, from the same places. Every place it reads and the arithmetic: behavior EffectShapesDrawnOnThePicture.
- V (state 2): each band's inner corners are written while the band before it is drawn (they are the same points); the last band of each quarter has its own calls. 80 quads in all.
- V (seen live 2026-12-31): the centre followed the unit as the camera turned during the action.
- V (state 3): two-call delayed free.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Referenced by

- Observed behaviours: [EffectShapesDrawnOnThePicture](../behaviors/EffectShapesDrawnOnThePicture.md)

## Notes

Name is ours (was sub_14035E5E8). Callback ids: 168, 169, 170, 171, 172. g_MoveTerrainCost and g_MoveRangeScratch are used as scratch memory here (named after another use).

## Open questions

None recorded.
