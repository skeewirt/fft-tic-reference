# MapLayer_PlaceCorners

- **Address:** `0x14027A7CC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapLayer_PlaceCorners(int layer, const void *matrix)`
- **Callers:** SceneColourPair_WriteVertexColours
- **Callees:** MapLayer_GetModel, Matrix_FromFixed, Matrix_PlacePoint

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out where the corners of one of the battle map's layers are, on the screen and, with an HD model, in the world.

## Behavior

- V: matrix: nine 16-bit numbers (4096 = 1) and the place as three dwords at +20; null without an HD model.
- V: the place on the screen comes from the matrix set last (the camera's times the layer's, and for a layer that hangs on another one times that one's), into the list at +56 of the layer's model.
- V: with an HD model the world place comes from the matrix given, into the list at +48. The caller, SceneColourPair_WriteVertexColours, builds it from the layer's own turn, place and size only: what the layer hangs on is left out.
- V (seen live 2026-12-16): a layer hung on another one, with its place counted from it, was drawn at that small place near the map's corner and did not follow the other layer's motion.

## State touched

- Calls: [MapLayer_GetModel](MapLayer_GetModel.md), [Matrix_FromFixed](Matrix_FromFixed.md), [Matrix_PlacePoint](Matrix_PlacePoint.md)

## Open questions

None recorded.
