# Ai_TileAllowsChosenAction

- **Address:** `0x1403888D8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool Ai_TileAllowsChosenAction(const uint8_t *tile)`
- **Callers:** Ai_PlanUnitOrTileTargets, Ai_PlanUnitPairs, sub_140388EB4, sub_14038BF34, sub_140321838
- **Callees:** Unit_HasStatusGroup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether a candidate tile suits the action the AI is evaluating: for the terrain command the tile's terrain must give the chosen ability, for any other action a nearby-unit test applies when the action's flag dword asks for it.

## Behavior

- V: the argument is a triple {x, height layer, y}; the tile record is g_BattleTileTable at 2048 x layer + 8 x x + 8 x map width x y (map width = the byte at 0x1418724E2).
- V: when the byte at 0x141873065 is non-zero and the tile record's byte +3 has its top three bits at 2 or more (value & 0xE0 at least 0x40), it returns 0 at once, before any other test.
- V: when g_CommandKind of the AI action's command byte is 4 (the terrain command, command 17), it returns 1 exactly when tbl_TerrainProperties[tile byte 0 & 0x3F] equals the ability word of g_AiCurrentAction +2 (table byte read at 0x140388971, compare at 0x14038897A); no other test applies.
- V: for any other command, when bit 0x08 of the action's flag dword (0x1418716B0) is clear it returns 1.
- V: with that bit set it walks the 21 unit records and returns 1 as soon as one qualifies: the record is in use (slot byte +1 not 0xFF), byte +155 has its high bit set, the side bits 0x30 of unit +494 equal the byte at 0x1418724E1, the unit is not in status group 4, it stands within one tile (Manhattan distance 1 or less) of the candidate, and the height test holds: twice the difference of the two tile records' height bytes (record byte +2, the unit's tile minus the candidate), adjusted by the low 5 bits of byte +3 of each record, gives a value below 6 whose half is above -3. When none qualifies it returns 0.
- I: the side-bits test and the nearby-unit window describe an action that needs a unit of a given side next to the target tile; which actions carry flag bit 0x08 was not read.

## State touched

- Calls: [Unit_HasStatusGroup](Unit_HasStatusGroup.md)

## Referenced by

- Appears in flows: [GeomancyCommandFromMenuToResolution](../flows/GeomancyCommandFromMenuToResolution.md)
- Called by: [Ai_PlanUnitPairs](Ai_PlanUnitPairs.md)
- Observed behaviours: [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Terrain half read at the instruction level; the nearby-unit half from the decompilation. The name is ours (the database label is sub_1403888D8).

## Open questions

? the meaning of bit 0x08 of the AI action's flag dword and which actions set it; ? the meaning of the byte at 0x141873065.
