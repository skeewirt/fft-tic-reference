# GeomancyAbilityFollowsTheTerrainUnderTheUnit

- **Kind:** observed behaviour
- **Scope:** engine (battle command 17)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TerrainProperties](../tables/TerrainProperties.md), [Unit_GetGeomancyAbility](../functions/Unit_GetGeomancyAbility.md), [BUi_CommandAddonFillActionMenu](../functions/BUi_CommandAddonFillActionMenu.md), [BattleRange_MarkRing](../functions/BattleRange_MarkRing.md), [BattleRange_ApplyShape](../functions/BattleRange_ApplyShape.md), [sub_140281488](../functions/sub_140281488.md), [BattleAction_ReleaseCharged](../functions/BattleAction_ReleaseCharged.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md), [AbilityRow_FillFixedOrTerrain](../functions/AbilityRow_FillFixedOrTerrain.md), [Ai_TileAllowsChosenAction](../functions/Ai_TileAllowsChosenAction.md), [Ai_BuildTargetTileMasks](../functions/Ai_BuildTargetTileMasks.md), [BTurn_QueueTerrainPoison](../functions/BTurn_QueueTerrainPoison.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Geomancy command (command 17, command kind 4) has no ability list of its own: the ability it uses is the byte of a 64-entry table picked by the terrain kind of the tile the unit stands on, and ten places read that byte to name, range, cost, resolve and plan it.

## Behavior

- V: the table (128 bytes in the read-only data) holds one byte per terrain kind 0..63 in its first half: an ability id; the second half holds one flag byte per kind of which only bit 7 (harmful terrain, BTurn_QueueTerrainPoison) is read.
- V: the terrain kind is the low six bits of the first byte of the unit's tile record in g_BattleTileTable (index 2048 x layer + 8 x x + 8 x map width x y, x and y from unit +0x4F and +0x50, layer from bit 7 of +0x51); every one of the ten readers of the first half masks the byte with 0x3F, so the index is always 0..63.
- V: the readers: the abilities menu row (0x1401565C8), the terrain ring and shape preview (0x14027FEDA, 0x1402800C4), the cost and charge builder (0x1402815B0), the charged-reaction release (0x140283105), the resolver (0x140309CF1), the usable-ability check (0x14030EBF6), the battle ability row (0x14033527B) and the two AI readers (0x140388971, 0x1403897CF).
- V: no pointer to the table exists and no data cross-reference lands on it: every reader loads the image base and adds the table's displacement and the index, and the table lies in read-only data, so the readers of the whole table are exactly eleven instructions in eleven functions (ten for the ability half, one for the flag half).
- V: the byte is used only as an ability id, never as an element, damage or flag; nothing reads it when a unit steps onto a tile, so the table decides nothing by itself: it names the ability command 17 would use there.
- V: the id space the lookups accept ends at 0x170 (368, the rows of the ability action table): the range readers return an error above it and the resolver replaces such an id by 0.
- V: every stock byte is an id of the twelve Geomancy abilities (126 to 137); the last 17 kinds (47 to 63) all give the same ability.
- V: the command id 17 is recognised in Unit_GetGeomancyAbility (it returns 0 for any other command), BUi_CommandAddonFillActionMenu (the menu row shows the command name joined with the terrain ability's name), AbilityRow_FillFixedOrTerrain (kind 17) and BattleAction_ReleaseCharged (reaction word 437).
- V: the unit's own usable Geomancy list must contain the terrain ability before Unit_GetGeomancyAbility returns it; the other readers do not check the list.

## Notes

The tile fetch has three spellings (the unit record, an explicit triple, unit slot 0 through absolute addresses); none of the readers calls BattleMap_GetTileRecord.

## Open questions

? which terrain kinds occur on which maps (the table maps all 64 kinds; map data was not read); ? whether byte +15 of the formula block (set from the caster's terrain kind in Battle_ResolveAction) is read by any formula through a wider copy (no direct read was found).
