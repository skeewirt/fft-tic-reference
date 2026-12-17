# MapPartsAreDrawnByTheirKind

- **Kind:** observed behaviour
- **Scope:** engine (RefinedBgMeshNode rows of the stock maps)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [NxdDataRefinedBgMeshNodeRow](../structs/NxdDataRefinedBgMeshNodeRow.md), [MapMesh_InitNodeFlags](../functions/MapMesh_InitNodeFlags.md), [MapMesh_NodeFlag16](../functions/MapMesh_NodeFlag16.md), [MapMesh_NodeMode](../functions/MapMesh_NodeMode.md), [MapMeshFile](../formats/MapMeshFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a part of a map's model is drawn goes by its kind: the outer side of the map and the painted shadow each have one setting of their own on nearly every map.

## Behavior

- V (data): the parts named GT_n_border (the sides of the block a map is cut from) have own_list 0 on 52 of 61 maps. So have 15 of 21 parts GT_n_waterside and 22 of 35 named FT_0; nearly every other part has 1.
- V (data): the parts named GT_n_shadow (a picture laid on the ground) have draw_mode_variant 0 on all 60 maps that have one; of all other parts one has 0 (a water splash).
- V: a part without a row is drawn as visible, with own_list 1, draw_mode_variant 1, no fade and no highlights (MapMesh_InitNodeFlags). V (data): ten maps have one row only: 4, 14, 18, 24, 26, 51, 65, 92, 93 and 96.
- V: the rows are those of the variation (second key) the battle runs with; a variation without rows takes those of 0.
- V (seen live 2026-12-16, map 85's model under another number): with both fields at 1 on every part the outline of the map against the background is a hard edge; with the two as in the stock rows it is soft as on the stock map, and nothing else in the picture changes.

## Open questions

? which of the two fields softens the outline (they were changed together).
