# FadeLayer_Request

- **Address:** `0x1401164F0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void FadeLayer_Request(GameUIManager *mgr, int requester, int layer, int kind, float seconds)`
- **Callers:** UIState_BeginTransition, ClassicMenu_RunScreenStack, sub_140120E7C, sub_1401B5444
- **Callees:** sub_1400E3E84

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Registers a requester on a fade layer and, when it is the first, starts the layer's fade to full colour.

## Behavior

- V: five arguments: the seconds are a float on the stack, passed on in xmm3 (the decompiler shows four).
- V: clears the manager's word +192; when the requester mask of the layer (+168 + 4 x layer) is still empty, sub_1400E3E84(layer, kind, seconds) animates the layer from the kind's start colour (or the layer's current colour when it is visible) to its end colour.
- V: then sets bit 'requester' (0..5; a larger number raises the vector length error) in +168 + 4 x layer, clears it in +180 + 4 x layer, and stores the layer at +196.
- I: the masks count who holds each layer, so a layer fades in once and stays until the last holder lets go (sub_1401163C4 is the release).

## State touched

- Writes: [g_GameUIManager](../globals/g_GameUIManager.md)

## Referenced by

- Called by: [UIState_BeginTransition](UIState_BeginTransition.md)
- Observed behaviours: [FadeLayerRequesterMasks](../behaviors/FadeLayerRequesterMasks.md)

## Notes

The colours come from FadeLayer_GetColours and the animation from FadeLayer_Animate (inside sub_1400E3E84). The layers are the three node pointers at agent 0 +64 / +72 / +80.

## Open questions

None recorded.
