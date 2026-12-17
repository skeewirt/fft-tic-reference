# MapWeatherKind

- **Kind:** observed behaviour
- **Scope:** engine (battle map block, weather)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapBlock_RunCommand](../functions/MapBlock_RunCommand.md), [EventCmd_Weather](../functions/EventCmd_Weather.md), [Formula_SceneVarElemMod](../functions/Formula_SceneVarElemMod.md), [Battle_MoveRange_WeatherCost](../functions/Battle_MoveRange_WeatherCost.md), [MapBlock](../formats/MapBlock.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Whether a battle map has weather at all and whether it rains or snows there is said by commands of the map's block.

## Behavior

- V: command 133 sets bit 1 of dword_140D3A830 (no weather here), 134 clears it; 137 sets bit 0 (snow), 136 clears it (rain). Each state of a map has one of each pair; command 138 ends the block.
- V: the drawing does not ask bit 1: EventCmd_Weather, started with 139 at the end of a map's load, starts the rain or snow that scene variable 35 names on every map. V (seen live 2026-12-16): rain with bit 1 set. The halls are dry because the battles there have the weather 0.
- V (data): 133 is on 45 maps, the halls, caves and the floors of the Deep Dungeon; 137 on maps 27, 28, 29, 30 and 49.
- V: the weather level is scene variable 35, 0 to 4. With bit 0 the levels 2 to 4 count as 5 to 7. Levels 3 and 4: lightning damage x 5/4, fire x 3/4. Levels 5 to 7: ice x 5/4. With bit 1 neither.
- V: the cost of a step on marsh, swamp, poisonous fen, salt flat and reeds (the zeros of g_MoveTerrainCostSets) is 1, at level 3 or 6 it is 2, at 4 or 7 it is 3; with bit 1 always 1.
- V: bows and crossbows (item categories 11 and 12) hit 3/4 as often at level 3 and 4 of variable 35 and 3/4 again at night; neither bit is asked there.
- V: EventCmd_Weather draws another set of drops with bit 0: 1 a burst and slow, where rain has 3 to 5 and is fast. V (seen live 2026-12-16): they are snow flakes, over the whole picture, by day and at night.

## Open questions

None recorded.
