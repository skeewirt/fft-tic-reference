# ClassicDrawingPathIsNotShownInEnhanced

- **Kind:** observed behaviour
- **Scope:** engine (Enhanced build, classic drawing code)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [UiAnim_DrawFrame](../functions/UiAnim_DrawFrame.md), [UiSprite_QueueQuad](../functions/UiSprite_QueueQuad.md), [WorldRoads_BuildMarkers](../functions/WorldRoads_BuildMarkers.md), [Battle_UnitStatusFillAlt](../functions/Battle_UnitStatusFillAlt.md), [SpriteAnim_Step](../functions/SpriteAnim_Step.md), [Opening_LoadMessageSprites](../functions/Opening_LoadMessageSprites.md), [sub_1402DF374](../functions/sub_1402DF374.md), [LegacyMenu_LoadRowList](../functions/LegacyMenu_LoadRowList.md), [EventText_ParseCommands](../functions/EventText_ParseCommands.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Enhanced game still runs parts of the classic drawing and layout code every frame, but what they draw does not reach the screen: the Enhanced interface draws the windows. Seen live 2026-12-04 on a traced play session (title, world map, roster, Status, a random battle).

## Behavior

- V (seen live): UiAnim_DrawFrame (0x140342070) ran every frame (60,533 calls in one traced session), but its quads never reach the screen: with its one call of UiSprite_QueueQuad (at 0x14034238B) skipped, a battle and the world map drew identical screenshots.
- V (seen live): WorldRoads_BuildMarkers (0x140341788) ran every frame on the world map, but with it returning at once a freshly loaded world map drew the same roads.
- V (seen live): Battle_UnitStatusFillAlt (0x140228778) fills the classic unit panel at each turn start (8 calls in one traced battle), but only the Enhanced unit panel is on screen during the turn.
- V (seen live): in the same traced play (title, world map, roster, Status, a random battle) SpriteAnim_Step, Opening_LoadMessageSprites, sub_1402DF374 (sub_1402DF374), LegacyMenu_LoadRowList and EventText_ParseCommands (sub_1401E226C) never ran.
- I: the tables that only these functions read (the widget frame sets and scripts, the road point lists, the status panel layouts and cell group pointers, the opening sprite lists and scripts, the legacy menu row lists, the event window command words) are therefore not shown in the Enhanced game as played; one traced session does not cover every screen.

## Open questions

? whether any screen outside the traced session (the opening, a classic-style message window, a legacy menu, an event window) runs the functions that never ran.
