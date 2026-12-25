# Ai_BuildTargetTileMasks

- **Address:** `0x140389554`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64 Ai_BuildTargetTileMasks(void)`
- **Callers:** Ai_SearchTargetTiles, sub_14038BF34
- **Callees:** RangeOverlay_BuildRowMasks, Unit_HasStatusGroup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the AI's per-row bit masks of tiles an action could be aimed at, one 16-bit word per map row and height layer, and for the terrain command keeps only tiles whose terrain gives the chosen ability.

## Behavior

- V: clears the 18-word row-mask arrays first; when the first value of g_AiCurrentAction reads negative it only copies a stored mask set chosen by the byte at 0x1418724CD and goes straight to the final overlay pass.
- V: otherwise, for every unit record whose candidate flag is set (the array at 0x14187232D), it builds the unit's range overlay (RangeOverlay_BuildRowMasks; mode 0 when g_AiTargetMode is 6, else 2) from the unit's tile (the three bytes of the unit record that hold x, y and the height layer, read through absolute addresses of the unit table) and ORs the rows into the working masks; the masks are then ANDed with the stored per-action reach masks and the working words are cleared.
- V: for each remaining candidate tile of each layer: when byte 0x141873065 is non-zero and the tile record's byte +3 & 0xE0 is at least 0x40 the tile's bit is cleared; for the terrain command (g_CommandKind of the command byte is 4) the tile's bit is also cleared unless tbl_TerrainProperties[tile byte 0 & 0x3F] equals the ability word of g_AiCurrentAction +2 (table byte read at 0x1403897CF, compare at 0x1403897D7).
- V: when bit 0x08 of the action's flag dword (0x1418716B0) is set, it builds a second mask from the four neighbours of every qualifying unit (side bits equal to the byte at 0x1418724E1, not in status group 4, the neighbour's height byte within 2 of the unit tile's) and ANDs the candidate masks with it, so only tiles next to such a unit remain.
- V: a final pass over the unit records ORs the overlay of each flagged unit into the output masks once more (mode 3 when g_AiTargetMode is 6, else 1).

## State touched

- Calls: [RangeOverlay_BuildRowMasks](RangeOverlay_BuildRowMasks.md), [Unit_HasStatusGroup](Unit_HasStatusGroup.md)

## Referenced by

- Observed behaviours: [AiAimsAreasFromTheRadius](../behaviors/AiAimsAreasFromTheRadius.md), [AiSeesSixteenColumnsAndEighteenRows](../behaviors/AiSeesSixteenColumnsAndEighteenRows.md), [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Read to the final overlay pass; the last part of the function (after the second overlay loop) was not read. The name is ours (the database label is sub_140389554).

## Open questions

? the end of the function after the last overlay loop; ? what the stored per-action reach mask arrays hold and who fills them.
