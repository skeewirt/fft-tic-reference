# MapFace_AddCornerDepth

- **Address:** `0x1400CB4AC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapFace_AddCornerDepth(float *depth, float corner)`
- **Callers:** MapMesh_DrawTexturedQuads, MapMesh_DrawTexturedTriangles, sub_140347764, sub_140347B8C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes one more corner of a map face into its depth record.

## Behavior

- V: with dword_142E80090 set it keeps the smallest depth at +8 and the largest at +12; else it adds the corner's to the sum at +4 and keeps the smallest at +8, which MapFace_DepthStep reads for a lit square.
- V: VideoState_InitDefaults sets dword_142E80090 to 0 and nothing else writes it: the sum is what counts.

## Referenced by

- Observed behaviours: [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md)

## Notes

Name is ours (was sub_1400CB4AC).

## Open questions

None recorded.
