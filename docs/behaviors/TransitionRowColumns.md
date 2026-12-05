# TransitionRowColumns

- **Kind:** observed behaviour
- **Scope:** engine (Transition table 100)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [Transition_GetParams](../functions/Transition_GetParams.md), [UIState_BeginTransition](../functions/UIState_BeginTransition.md), [UIState_EndTransition](../functions/UIState_EndTransition.md), [FadeLayer_GetColours](../functions/FadeLayer_GetColours.md), [FadeLayer_Animate](../functions/FadeLayer_Animate.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the Transition row columns do in the screen fade.

## Behavior

- V: begin_fade_time (+0x8) is the length of the fade out; the state's timer is begin_fade_time + hold_time (+0xC).
- V: end_fade_time (+0x10) is the length of the reverse fade of UIState_EndTransition.
- V: fade_type (+0x4) values 2 and 4 set the first derived flag and values other than 3 and 4 set the second; ids 1..4 also fade layer 0.
- V: the first derived flag is the fade colour kind (0 black, 1 white) and the second the fade layer (1, or 0 for types 3 and 4): UIState_BeginTransition passes them as kind and layer to FadeLayer_Request / FadeLayer_SetLevel (registry TransitionFadeTypes).

## Open questions

None recorded.
