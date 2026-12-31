# Battle_StateFrameCommon

- **Address:** `0x140236468`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Battle_StateFrameCommon(void *state, unsigned int a2)`
- **Callers:** BattleAction_Kickoff, Battle_TimelineFocusCamera, DeepDungeon_FinishLightChange, sub_140210AF0 and 17 battle state handlers
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The step many battle states run each frame: the cursor tile's surface and depth for the HUD, the event skip tick and the fade of a screen tint.

## Behavior

- V: counts dword_140D4056C up, copies the shown list object to g_ListAlias, then reads fields 0, 3 and 4 of the tile under the battle cursor with BattleMap_GetTileField, from the cursor's x, y and level words (dword_140C6AFB8, dword_140C6ADAC, dword_140C6AFBC, each as a signed 16-bit number): field 0 (the surface) into word_1407DCF80 and, through the two surface tables tbl_MapSurfacePairConstant and byte_14067E111, into word_1407DCF82 and word_1407DCF84; field 4 into word_1407DCF88; field 3 plus twice field 4 into word_1407DCF86. Nothing tests the cursor against the map first.
- V: writes 0xFFFEFFFE into the first two dwords of xmmword_140783290 (four words of -2); when word_140D408E8 is set, its second argument is replaced by dword_142FEC518 before EventScript_SkipTick.
- V: with the cursor on no tile the three words are 255 (seen live 2026-12-18, a battle whose setup gave its map no deployment cells): the read is of tile 255 + 255 x width + 255 x the tiles of a level, about 0.5 MB past the start of the game's tile table, inside the exe's data, so it returns nonsense values and goes on.
- V: then EventScript_SkipTick, a tint that steps by 3 a frame up to 30 or down to 0 (dword_142FEC534 / dword_142FEC538), sub_140237FA4, and a flag word_142FF8260 that follows three pointers of off_140783088.

## State touched

- Calls: [EventScript_SkipTick](EventScript_SkipTick.md), [sub_140237FA4](sub_140237FA4.md)
- Writes: [g_ListAlias](../globals/g_ListAlias.md)

## Referenced by

- Called by: [BattleTarget_PickTileStep](BattleTarget_PickTileStep.md), [Battle_StateConfirmAction](Battle_StateConfirmAction.md), [Battle_TimelineFocusCamera](Battle_TimelineFocusCamera.md), [sub_14020C704](sub_14020C704.md), [sub_14020CC50](sub_14020CC50.md)

## Open questions

None recorded.
