# SceneUnit_GetDrawPoint

- **Address:** `0x140261F60`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_GetDrawPoint(int16_t *out, const void *scene)`
- **Callers:** SceneUnit_Draw, SceneUnit_UpdateMotion, SceneUnit_BuildLightRequest, SceneUnit_BuildStatusIconPieces, UnitSprite_DepthSort, Unit_ScreenSpan, BattleFormation_DrawUnits, ClutFade_UnitSlotByTerrain, sub_140261C54, sub_140261FCC, sub_140266910, sub_14026D06C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the point a battle unit's sprite is drawn at, in the scene unit's classic units: its position plus the offsets its sequence and its other motion add.

## Behavior

- V: out[0] (x) = +0x4C + +0x5C + +0x6C; out[1] (height) = +0x4E + +0x5E + +0x6E + +0x82; out[2] (z) = +0x50 + +0x60 + +0x70 (all signed words of the scene unit).
- V: SceneUnit_Draw calls it for every piece list of the unit (the body and the other layers) and hands the result to SceneUnit_DrawList as the list's position.
- V (seen live 2026-12-13, a random battle, a unit standing still): the point equalled the tile centre (28 x tile + 14 on x and z) and the ground height; the unit's HD sprite pieces placed it at world = 4 x the point + (-276, 0, 0): the median of 240 drawn frames while the camera turned through all four angles, and a placement on that point stayed on the tile at each angle (the point recovered from the pieces' corners and their offsets in the frame record, 4 world units a classic pixel along the billboard's axes).

## Referenced by

- Called by: [SceneUnit_BuildShadowQuad](SceneUnit_BuildShadowQuad.md)

## Notes

Read whole in IDA (2026-12-13); was sub_140261F60. The sequence commands write +0x5C..+0x60 (SceneUnit_StepSequence); +0x82 is the small hover SceneUnit_ClampToGround animates.

## Open questions

? what writes +0x6C..+0x70; ? whether the world offset (-276, 0, 0) depends on the map (seen in one battle).
