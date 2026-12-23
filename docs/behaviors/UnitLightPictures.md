# UnitLightPictures

- **Kind:** observed behaviour
- **Scope:** engine (unit drawing on battle maps)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SceneUnit_BuildLightRequest](../functions/SceneUnit_BuildLightRequest.md), [CharaRender_UnitLight](../functions/CharaRender_UnitLight.md), [CharaRender_LutUvForQuad](../functions/CharaRender_LutUvForQuad.md), [MapTextures_LoadSystemSlots](../functions/MapTextures_LoadSystemSlots.md), [NxdDataRefinedBgSystemTextureRow](../structs/NxdDataRefinedBgSystemTextureRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Units are not lit by the scene's lights: their light is in eight pictures of the map, four numbers for each tile and each quarter the camera can stand in.

## Behavior

- V: picture n of the map's eight is quarter n & 3 of the camera, ((yaw + 1024) >> 10) & 3, on level n >> 2 (0 the ground, 1 above). The stock names say the same: lut_chara_a to _d, then _0 or _1.
- V (seen live 2026-12-16 from all four sides, with pictures lit from the low x side): a is the view from the low x, low y corner, b from high x, low y, c from high x, high y, d from low x, high y. At rest the yaw is 0xE00, 0x200, 0x600 and 0xA00.
- V: a tile has 4 x 4 pixels, from the picture's bottom left corner (x to the right, the tile's y upward): columns 0 and 1 for the left half of the sprite as drawn, 2 and 3 for the right, rows 0 and 1 for the feet, 2 and 3 for the head. The place within the block comes from the sprite's own size (CharShapeLUTParam), so the light runs smoothly over it.
- V (data): the pictures are 128 x 128, so 32 tiles each way fit.
- V: the place is worked out in half tiles and multiplied by 1/64 (dword_140722CBC, read four times in CharaRender_LutUvForQuad), whatever the picture's size, then kept between 0 and 1: on a tile past 31 every corner of the sprite reads the picture's edge, the right half and the head of the last tile, so the unit has one flat light.
- V: a pixel of 128 leaves the sprite's colour as it is, twice that doubles it. When a unit moves to a tile with another light, the two are blended over a few frames.
- V: in a story battle the picture's name is the element of texture_names with the variation's number; in a random battle the element of texture_names_2 with the variation's lighting_kind less 1.

## Open questions

None recorded.
