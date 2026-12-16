# MapFacesHideByTheCamerasEighth

- **Kind:** observed behaviour
- **Scope:** engine (battle map drawing)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapMesh_DrawTexturedTriangles](../functions/MapMesh_DrawTexturedTriangles.md), [MapMesh_DrawTexturedQuads](../functions/MapMesh_DrawTexturedQuads.md), [MapMeshFile](../formats/MapMeshFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A face of the map is drawn from its front only, and can besides be hidden from any of eight camera views, each an eighth of a turn. That is how walls near the camera get out of the way.

## Behavior

- V: view number = ((yaw - 1) >> 9 & 7) + 1; a face is left out when its visibility word has the bit of the present view. The camera rests at yaw 0x200, 0x600, 0xA00 and 0xE00 = views 1, 3, 5 and 7.
- V (seen live 2026-12-15): the camera stands on the high x side in views 1 to 4, high y in 3 to 6, low x in 5 to 8, low y in 7, 8, 1 and 2. A face with the bits of views 3 to 6 is gone in both rest views of the high y side and drawn in the other two.
- V (seen live 2026-12-15): a face shows only from the side its corners run counter-clockwise on.
- V (data): inner walls of the stock maps are such sheets; the flagged ones carry the two views at the ends of their side's range (1 and 4, 3 and 6, 5 and 8, 2 and 7), where the sheet is seen at a sharp angle.

## Open questions

None recorded.
