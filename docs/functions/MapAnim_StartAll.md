# MapAnim_StartAll

- **Address:** `0x1400C7B24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapAnim_StartAll(void *anim)`
- **Callers:** MapAnim_Load, MapRenderer_ReuseLoadedMesh
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts every animation entry of the loaded map back to its start.

## Behavior

- V: an entry with a kind gets that kind, run state 1 and nine positions of 0; the number of entries is the one of the map's anim file.

## Open questions

None recorded.
