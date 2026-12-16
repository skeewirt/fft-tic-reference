# MapMesh_SetFaceLight

- **Address:** `0x140249D8C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapMesh_SetFaceLight(int command)`
- **Callers:** MapMesh_ResetFaceLight, MapMesh_SetFaceWords
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Switches the faces of the battle map between the scene's light and their own colour, or paints the ones with their own colour.

## Behavior

- V: command 70: for every textured face, bit 0 of its flag word becomes bit 15. Bit 15 is what the map's file says, bit 0 what the drawing code reads.
- V: command 71: bit 0 is cleared on every textured face. No call with 71 was found.
- V: command 148: the colour dword_142FF8494 is written to the corners of every textured face whose bit 15 is clear. The colour is set to 128, 128, 128 by MapBlock_ResetScene; no other write of it was found.
- V (tested live 2026-12-16): with another colour in that place command 148 recoloured the faces with bit 15 clear and no others.

## Referenced by

- Called by: [MapMesh_ResetFaceLight](MapMesh_ResetFaceLight.md), [MapMesh_SetFaceWords](MapMesh_SetFaceWords.md)

## Open questions

None recorded.
