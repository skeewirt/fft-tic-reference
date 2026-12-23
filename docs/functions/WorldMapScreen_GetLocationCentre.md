# WorldMapScreen_GetLocationCentre

- **Address:** `0x14015C9BC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMapScreen_GetLocationCentre(void *screen, float *xy, unsigned int place)`
- **Callers:** sub_14015C8C8, sub_14015CA54, sub_14015CD08, sub_14015D7AC
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the middle of a place's picture on the world map.

## Behavior

- V: only for places up to 47 with a node: reads the size node of the place's entry (screen + 24 x (place + 22), which is the second pointer of its 24-byte entry at +520): place x, y at +56 / +60 plus half its width and height (+64 / +68) times the map's scale (float +80 of the node at screen +2376, 1.0 without one).

## Open questions

None recorded.
