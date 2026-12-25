# UIState_BeginTransition

- **Address:** `0x1401DDEC4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `_DWORD *UIState_BeginTransition(float *state, unsigned int id)`
- **Callers:** not recorded
- **Callees:** Transition_GetParams, FadeLayer_Request, FadeLayer_SetLevel, sub_1400E4034

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the fade out of a screen transition from a Transition row.

## Behavior

- V: Transition_GetParams fills six values; as requester 1 it starts the fade of layer out[5] with colour kind out[4] over begin_fade_time seconds through FadeLayer_Request, or sets that layer at once to level 1.0 through FadeLayer_SetLevel when sub_1400E4034 finds a fade layer whose node +56 has byte +105 set (it scans the three layers).
- V: transition ids 1..4 also set layer 0 to level 1.0 with kind out[4] (FadeLayer_SetLevel).
- V: the state's timer (*a1) = begin_fade_time + hold_time (+0x8 + +0xC).

## State touched

- Calls: [Transition_GetParams](Transition_GetParams.md), [FadeLayer_Request](FadeLayer_Request.md), [FadeLayer_SetLevel](FadeLayer_SetLevel.md)

## Referenced by

- Called by: [Boot_Update](Boot_Update.md), [Game_MainLoop](Game_MainLoop.md), [OpeningTask_10](OpeningTask_10.md), [SaveLoad_RunUntilClosed](SaveLoad_RunUntilClosed.md), [SceneEnd_Apply](SceneEnd_Apply.md), [UILauncher_Update](UILauncher_Update.md), [UISaveLoad_Open](UISaveLoad_Open.md), [UISaveLoad_StateSourcePick](UISaveLoad_StateSourcePick.md), [WorldMenu_SetFade](WorldMenu_SetFade.md), [sub_1401839E4](sub_1401839E4.md)
- Observed behaviours: [FadeLayerRequesterMasks](../behaviors/FadeLayerRequesterMasks.md), [TransitionRowColumns](../behaviors/TransitionRowColumns.md)
- Resolves registries: [TransitionFadeTypes](../registries/TransitionFadeTypes.md)

## Open questions

None recorded.
