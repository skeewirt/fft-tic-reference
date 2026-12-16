# MapAnim_LookupStep

- **Address:** `0x1400C7734`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int MapAnim_LookupStep(void *mesh, int animId, const int *values, float *stepA, float *stepB, int *maskA, int *maskB)`
- **Callers:** HdLayer_BuildTextures (0x140416E8F passes the layer value as the animation id)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Looks up the animation entry for an animation id among the entries the map's RefinedBgAnim rows produced and returns the two step values and their masks.

## Behavior

- V: scans the entries at mesh +3111840 (count from the mesh file) for one whose kind is 1, 2, 5, 6 or 7 and whose second word equals the animation id, then reads that entry's per-entry animation arrays; a second scan accepts kinds 6 and 7 only.
- V: returns the two step values and a mask for each; sub_1400C729C is the kind-to-overlay-array switch the map code uses.

## State touched

- Reads: [MapAnimSetEntry.kind](../structs/MapAnimSetEntry.md#kind), [MapAnimSetEntry.anim_id](../structs/MapAnimSetEntry.md#anim_id)

## Referenced by

- Reads file formats: [MapAnimFile](../formats/MapAnimFile.md)

## Open questions

None recorded.
