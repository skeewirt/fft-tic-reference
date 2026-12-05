# TransitionFadeTypes

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [Transition_GetParams](../functions/Transition_GetParams.md), [UIState_BeginTransition](../functions/UIState_BeginTransition.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the Transition row's fade_type (+0x4) selects: the fade layer and the colour kind that UIState_BeginTransition passes to the fade layer functions (Transition_GetParams out[5] = layer, out[4] = kind).

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="layer1black"></a>1 | `Layer1Black` |  | V | Layer 1, kind 0 (transparent black to black). |
| <a id="layer1white"></a>2 | `Layer1White` |  | V | Layer 1, kind 1 (transparent white to white). |
| <a id="layer0black"></a>3 | `Layer0Black` |  | V | Layer 0, kind 0. |
| <a id="layer0white"></a>4 | `Layer0White` |  | V | Layer 0, kind 1. |

## Behavior

- V: any other value gives layer 1, kind 0 (the same as 1).

## Notes

The colours per kind are the registry FadeLayerColourKinds.

## Open questions

None recorded.
