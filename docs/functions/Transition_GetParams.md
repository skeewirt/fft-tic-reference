# Transition_GetParams

- **Address:** `0x1401DDFA4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void Transition_GetParams(void *owner, int id, float out[6])`
- **Callers:** UIState_BeginTransition
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the parameters of one Transition row.

## Behavior

- V: out[0..3] = the row's +0x4 (fade_type), +0x8 (begin_fade_time), +0xC (hold_time), +0x10 (end_fade_time); out[4] = 1 when fade_type is 2 or 4, else 0; out[5] = 1 when fade_type is neither 3 nor 4, else 0.
- V: out[4] is the fade colour kind (0 black, 1 white: FadeLayer_GetColours kinds 0 / 1) and out[5] the fade layer: UIState_BeginTransition passes out[5] as the layer and out[4] as the kind to FadeLayer_Request / FadeLayer_SetLevel, which hand them to FadeLayer_GetColours (registry TransitionFadeTypes).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [UIState_BeginTransition](UIState_BeginTransition.md)
- Observed behaviours: [TransitionRowColumns](../behaviors/TransitionRowColumns.md)
- Resolves registries: [TransitionFadeTypes](../registries/TransitionFadeTypes.md)

## Open questions

None recorded.
