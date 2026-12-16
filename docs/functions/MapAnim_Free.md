# MapAnim_Free

- **Address:** `0x1400C78FC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapAnim_Free(void *anim)`
- **Callers:** MapAnim_Load, MapRenderer_ApplyMapRow, sub_1400D5058, sub_14020F328
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Frees the map's anim file and clears its 32 entries.

## Behavior

- V: frees the file buffer, sets the loaded id to -1 and zeroes every entry's run state and positions.

## Open questions

None recorded.
