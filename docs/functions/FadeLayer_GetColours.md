# FadeLayer_GetColours

- **Address:** `0x1401D2554`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void FadeLayer_GetColours(void *root, int kind, int layer, uint32 *from, uint32 *to)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the start and end colour of a fade for a fade kind.

## Behavior

- V: kind 0: transparent black -> black; 1: transparent white -> white; 2: 0 -> 0x80000000; 3: white -> black; 4: black -> white; 6: the layer's own colour (read from the layer's node) with alpha 0 -> alpha 255; the constant 0x80000000 of kind 2 is a literal of the decompilation (a stored value). Any other kind (5, 7 and above) writes nothing.

## Referenced by

- Observed behaviours: [TransitionRowColumns](../behaviors/TransitionRowColumns.md)
- Resolves registries: [FadeLayerColourKinds](../registries/FadeLayerColourKinds.md)

## Open questions

None recorded.
