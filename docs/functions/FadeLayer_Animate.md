# FadeLayer_Animate

- **Address:** `0x1401D27BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void FadeLayer_Animate(void *layer, float seconds, uint32 from, uint32 to, int mode)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs a colour fade on a fade layer's 'rect' animation.

## Behavior

- V: the animation length is seconds x 60 frames; the keyframe colours are from and to.

## Referenced by

- Observed behaviours: [TransitionRowColumns](../behaviors/TransitionRowColumns.md)

## Open questions

None recorded.
