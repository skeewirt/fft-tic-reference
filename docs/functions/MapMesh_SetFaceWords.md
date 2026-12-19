# MapMesh_SetFaceWords

- **Address:** `0x1402555A0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_SetFaceWords(short *words)`
- **Callers:** MapBlock_RunCommand
- **Callees:** MapMesh_SetFaceLight

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Command 44 of a map's resource file: gives the faces of the original polygons their flag words and the unlit ones their neutral colour.

## Behavior

- V: in the classic mode the words come from the file (the low two bits cleared; single faces of maps 14, 16, 39 and 82 are changed by number). In the Enhanced mode the words stay those of the model's file.
- V: in both cases a textured face whose bit 15 is clear gets the corner colour 128, 128, 128.
- V: ends with command 70 of MapMesh_SetFaceLight, so bit 0 of every textured face follows bit 15.
- V (seen live 2026-12-16): in a battle every textured face held both bits or neither.

## State touched

- Calls: [MapMesh_SetFaceLight](MapMesh_SetFaceLight.md)

## Referenced by

- Observed behaviours: [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md), [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)

## Open questions

None recorded.
