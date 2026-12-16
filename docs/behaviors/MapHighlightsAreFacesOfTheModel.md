# MapHighlightsAreFacesOfTheModel

- **Kind:** observed behaviour
- **Scope:** engine (battle map highlights)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TileOverlay_RefreshMarks](../functions/TileOverlay_RefreshMarks.md), [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [MapMesh_TileOfQuad](../functions/MapMesh_TileOfQuad.md), [MapMeshFile](../formats/MapMeshFile.md), [NxdDataRefinedBgMeshNodeRow](../structs/NxdDataRefinedBgMeshNodeRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The blue, yellow and red squares of a battle are faces of the map's model: thin squares over the tiles, in a part whose RefinedBgMeshNode row is interactive. A map without them shows no squares.

## Behavior

- V: only faces of interactive parts get a mark; the tile is the one written in the face.
- V (data): the squares lie 0.2 above the tile's top and follow its slope; on a water tile they lie on the water, depth steps above the height.
- V (data): where the ground is uneven a square is several faces, cut from the ground it lies on: the flat top of a rock and a skirt over its edge, two thirds of a height step deep at most on the four tiles of map 85 measured. That map's squares are 267 faces.
- V (data): the stock models have a square over every tile the cursor can go to (9,519 of 9,519) and over 2 of the 128 it cannot; some are cut around scenery.
- V (data): 33 maps have none, made for story scenes: 1, 4, 8, 9, 11, 14, 18, 20, 21, 23, 24, 26, 37, 38, 41, 43, 45, 46, 48, 51, 53, 62, 65, 68, 73, 92 to 96, 100, 104 and 115.
- V (tested live 2026-12-15): the squares are all the marks need. Nothing else on a story map such as 62 keeps deployment, moves and turns from working.

## Open questions

None recorded.
