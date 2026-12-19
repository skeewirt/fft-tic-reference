# DrawFrames_Init

- **Address:** `0x14024BA24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void DrawFrames_Init(void)`
- **Callers:** sub_140210AF0
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets up the two draw frames of the battle scene: the frame pointer, each frame's ordering table pointer and the fixed records in them.

## Behavior

- V: qword_140DE2BC8 = 0x140DE2BE0 (frame 0); for each of the two frames (1,783,656 bytes apart) the ordering table pointer at frame +1769640 = 0x1411A3A70 + 6,144 x frame, then 64 records of 80 and of 136 bytes near its end get their kind bytes.
- V: the frame's face draw records come first: 144 bytes a textured triangle from +0, 184 bytes a textured quad from +0x90000 (4,096 of each; SceneColourPair_WriteVertexColours passes these bases to the draws).

## Referenced by

- Observed behaviours: [MapModelStorageHoldsFourThousandFacesAKind](../behaviors/MapModelStorageHoldsFourThousandFacesAKind.md)

## Open questions

None recorded.
