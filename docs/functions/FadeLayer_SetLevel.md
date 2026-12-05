# FadeLayer_SetLevel

- **Address:** `0x1401DDE04`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void FadeLayer_SetLevel(GameUIManager *mgr, int requester, int layer, int kind, float level)`
- **Callers:** UIState_BeginTransition, UIState_EndTransition, sub_1401E1300, sub_1401E189C, sub_140256594
- **Callees:** sub_1400E3F10

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets a fade layer at once to a level between its start and end colour, registering or releasing the requester.

## Behavior

- V: clears the manager's word +192 and the requester's bit in +180 + 4 x layer.
- V: level above about 1.19e-7, or kind 3 or 4: sets the requester's bit in +168 + 4 x layer and calls sub_1400E3F10(layer, kind, level), which blends each colour byte from start to end by the level and sets it at once (with a zero alpha it calls sub_1401D1EAC(layer, 1) instead).
- V: level 0 with another kind: clears the bit; only when no requester is left is the layer set to level 0.
- V: stores the layer at +196.

## State touched

- Writes: [g_GameUIManager](../globals/g_GameUIManager.md)

## Referenced by

- Called by: [UIState_BeginTransition](UIState_BeginTransition.md)
- Observed behaviours: [FadeLayerRequesterMasks](../behaviors/FadeLayerRequesterMasks.md)

## Notes

UIState_BeginTransition calls it with level 1.0 instead of FadeLayer_Request when sub_1400E4034 finds one of the three fade layers whose node +56 has byte +105 set (I: a layer already showing).

## Open questions

None recorded.
