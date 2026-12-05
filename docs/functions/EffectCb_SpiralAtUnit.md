# EffectCb_SpiralAtUnit

- **Address:** `0x14035E5E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_SpiralAtUnit(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectAnchor_GetPoint, SceneObject_FindBySlot, sub_1400D2FA4, Math_RotateTranslateVector, EffectNxd_SpriteKindA, sub_14038DBDC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the four-fold symmetric spiral of 80 scrolling quads like EffectCb_SpiralOverlay, but centred on the screen position of an anchored scene object (a unit) and accelerating outward.

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): allocates 29592 bytes, initialises 2 x 80 sprite records, texture position from emitter +204/+206 plus 3 for effects 467..472 (subtraction chain); state 2.
- I (state 2): gets the anchor point with EffectAnchor_GetPoint, looks up the scene object of the anchor slot with SceneObject_FindBySlot, adds its position, projects it with Math_RotateTranslateVector (after sub_1400D2FA4), then builds the spiral ring table as in EffectCb_SpiralOverlay. Position and velocity of the spiral centre are accumulated in the scratch (dword_141882660/664, 1418826A0/A4 with acceleration 1418826B0/B4); it writes 80 sprite records plus extra edge records at offsets 738, 1658, 2578 and 3498 of the buffer (more EffectNxd calls), links them at the depth of g_MoveTerrainCost scratch and the depth table, and toggles the buffer.
- V (state 3): two-call delayed free.
- V: sprite quads through EffectNxd_SpriteKindA, 8 call sites.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectAnchor_GetPoint](EffectAnchor_GetPoint.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [EffectNxd_SpriteKindA](EffectNxd_SpriteKindA.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). The per-frame state of this long function was skimmed: its details are tagged I. Name is ours (was sub_14035E5E8). Callback ids: 168, 169, 170, 171, 172. Same ring generation as EffectCb_SpiralOverlay; this one is anchored to a unit.

## Open questions

? The role of the extra four edge record groups at 738, 1658, 2578, 3498 (closing cap, outline) was not settled; g_MoveTerrainCost and g_MoveRangeScratch are reused as scratch memory here (named after another use).
