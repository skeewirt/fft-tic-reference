# MapMesh_ResetFaceLight

- **Address:** `0x14024B968`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_ResetFaceLight(int a1)`
- **Callers:** Deployment_Finish, sub_140255D8C
- **Callees:** MapMesh_SetFaceLight

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the light of the map's faces back to what the map says.

## Behavior

- V: with 0 it resets a field of every textured face's draw record, then runs commands 70 and 148 of MapMesh_SetFaceLight.

## State touched

- Calls: [MapMesh_SetFaceLight](MapMesh_SetFaceLight.md)

## Open questions

None recorded.
