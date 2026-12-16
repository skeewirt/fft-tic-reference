# MapMesh_StockNodeOffset

- **Address:** `0x1400C8D94`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapMesh_StockNodeOffset(int mapId, int node, float *x, float *y, float *z)`
- **Callers:** MapMesh_Load, MapMesh_InitNodeFlags
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

A hard-coded list of the moving parts of ten stock maps: the layer each belongs to and its pivot; 0 for every other map and node.

## Behavior

- V: ids above 116 return 0 at once (the stock renderer tables end at 116); for the listed maps and nodes it returns a kind number and fills the three offsets.
- V: the listed maps are 6, 36, 38, 40, 41, 47, 53, 55, 73 and 103, those whose HD model has moving layers; the number returned is the moving layer (1 to 8) the part belongs to, and the offsets are that layer's pivot.
- V: MapMesh_Load takes the offsets off the part's corners, so a layer's corners, which lie at their place on the map in the file, turn about their own origin.
- V (data): the offsets equal the place of the layer's first pose (motion 0, step 0) in the map's main resource file.

## Referenced by

- Called by: [MapMesh_InitNodeFlags](MapMesh_InitNodeFlags.md), [MapMesh_Load](MapMesh_Load.md)

## Open questions

? who reads the layer number MapMesh_InitNodeFlags keeps in the node's slot.
