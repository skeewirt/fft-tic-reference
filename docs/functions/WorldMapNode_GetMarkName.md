# WorldMapNode_GetMarkName

- **Address:** `0x14015CC3C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *WorldMapNode_GetMarkName(void *screen, char mark)`
- **Callers:** WorldMapNode_SetLocationState, sub_14015E458, sub_14015E604, sub_14015E8F8, sub_14015EA90
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The name of the child node that shows a story mark on a world-map place.

## Behavior

- V: 1 gives 'Quest', 2 'MidwayPoint', 3 'Next'; another value the empty string.

## Referenced by

- Called by: [WorldMapNode_SetLocationState](WorldMapNode_SetLocationState.md)

## Notes

Was sub_14015CC3C.

## Open questions

None recorded.
