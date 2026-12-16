# DeepDungeon_StartLightChange

- **Address:** `0x140202930`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int DeepDungeon_StartLightChange(void)`
- **Callers:** Battle_CommandTask, sub_14020435C, sub_140210AF0
- **Callees:** SceneVar_Read, SceneVar_Write, MapBlock_LoadTask

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes a floor of the Deep Dungeon lighter or darker when the number of crystals on it has changed.

## Behavior

- V: only while g_BattleModeFlag is 4. Counts the scene's units drawn with look 0x9B (a crystal), at most 4, and compares the count with variable 112.
- V: when they differ the count goes into variable 112 and the map's block is loaded again for its light (MapBlock_LoadTask with 117); dword_142FCF860 is 1 until that is done.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md), [MapBlock_LoadTask](MapBlock_LoadTask.md)

## Open questions

None recorded.
