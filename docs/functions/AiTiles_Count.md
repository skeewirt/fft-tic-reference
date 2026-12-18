# AiTiles_Count

- **Address:** `0x14038C7B8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long AiTiles_Count(const uint16_t *set)`
- **Callers:** Ai_BuildTargetTileMasks, sub_14038BF34
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Counts the tiles of an AI tile set on the map.

## Behavior

- V: both levels, rows below the depth, columns below the width.

## Referenced by

- Called by: [sub_14038BF34](sub_14038BF34.md)

## Open questions

None recorded.
