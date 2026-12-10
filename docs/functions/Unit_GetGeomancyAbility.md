# Unit_GetGeomancyAbility

- **Address:** `0x14030EB44`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `uint16_t Unit_GetGeomancyAbility(int unit_slot, uint8_t command)`
- **Callers:** Unit_CommandHasUsable
- **Callees:** sub_14030DB88, sub_14030E368

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Geomancy ability a unit can use where it stands: the ability of its tile's terrain when the unit's usable Geomancy list holds it.

## Behavior

- V: it returns 0 when sub_14030DB88 finds no live unit or the command is not 17, and 0 when the usable list sub_14030E368 builds (a 20-word stack list) is empty.
- V: the tile is g_BattleTileTable record (unit +0x50) x map width (g_BattleMapSize byte 0) + (bit 7 of unit +0x51) x 256 + unit +0x4F, 8 bytes a record; its byte 0 & 0x3F is the terrain kind, and the byte tbl_TerrainProperties[kind] is the ability.
- V: it returns that ability (a word, zero-extended byte) when a list word equals it, else 0.
- V (seen live): called directly for a unit with every Geomancy slot learned it returned 0x80 (ability 128) for its tile, as Unit_CommandHasUsable(unit, 17, 4) did; choosing Geomancy in the battle Abilities list went straight to targeting (no list of its own).

## State touched

- Calls: [sub_14030DB88](sub_14030DB88.md), [sub_14030E368](sub_14030E368.md)

## Referenced by

- Called by: [Unit_CommandHasUsable](Unit_CommandHasUsable.md)

## Notes

Name is ours (was sub_14030EB44). AbilityRow_FillFixedOrTerrain reads the same tile and terrain table for kind 17.

## Open questions

None recorded.
