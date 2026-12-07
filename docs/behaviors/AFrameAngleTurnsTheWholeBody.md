# AFrameAngleTurnsTheWholeBody

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnit_DrawFrame](../functions/SceneUnit_DrawFrame.md), [tbl_SpritePieceAngles](../globals/tbl_SpritePieceAngles.md), [g_SpriteFrameTables](../globals/g_SpriteFrameTables.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The angle index in byte 0 of a body frame record turns the whole body about its ground point in the HD drawing too. One edited record of a shared frame table turns that frame for every unit using the table.

## Behavior

- V (code read): SceneUnit_DrawFrame writes tbl_SpritePieceAngles[byte 0 >> 3] into the piece list (+12); the table holds 26 angles in 1/4096 of a turn (0, 182, 262, 301, 304, 307, 341, 489, 512, 626, 683, 797, 1024, 1365, 1366, 1422, 1456, 1479, 1536, 1593, 1650, 1707, 1741, 1763, 1821, 1877), so 0 to about 165 degrees one way; flip bits give the mirror side.
- V (seen live 2026-12-06, a random battle, Enhanced HD): angle index 12 (1024, a quarter turn) written into frames 0..40 of the type-1 human table drew the Squire, Chemist, Knight and Archer units on screen lying on their sides, each in its own sprite and colours; restoring the 41 bytes stood them up again.
- V (seen live 2026-12-06, the same battle zoomed in): angle index 6 (341, about 30 degrees) tilted every human unit; index 18 (1536, 135 degrees) put the bodies head down under the floor, turned about the feet and hidden by the ground; the female human table (another frame table, 76 frames) turned the same way as the male one (84 frames).
- V (seen live): every piece given its top-bottom flip bit (piece word bit 15) and the new y = top + bottom - y - height (top and bottom of the frame's pieces) drew each unit upside down, still standing on its tile.
- V (seen live): an edited record shows only when a sequence next draws that frame: a unit holding a frame keeps its old piece list until its sequence steps or a motion is requested again.

## Notes

The held weapon layer is a separate list and was not turned (it has its own angle word).

## Open questions

? the pivot for the larger angles on frames of several pieces (only the quarter turn was seen).
