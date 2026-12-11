# AbilityRow_FillFixedOrTerrain

- **Address:** `0x1403351FC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void AbilityRow_FillFixedOrTerrain(void *row, int kind, char *work_record, int64_t a4)`
- **Callers:** sub_14022CBE4, EventMenu_NodeListTask
- **Callees:** AbilityRow_FillFromKey, Ability_GetAuxRecord, JobScreen_BuildLearnableList, JobRecord_FromJobId

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a battle ability row for one of three fixed cases (ability 479, ability 480, or the ability of the terrain the unit stands on) with the job that taught it.

## Behavior

- V: kind 2 takes ability 479, kind 3 ability 480, kind 17 the ability tbl_TerrainProperties gives for the unit's tile (g_BattleTileTable at the unit's x +79, y +80 and height layer +81 bit 7; the property & 0x3F); any other kind returns at once.
- V: AbilityRow_FillFromKey(row, key, work record, a4) fills the row; when Ability_GetAuxRecord answers, the aux record's byte 7 goes to row +172.
- V: JobScreen_BuildLearnableList(work record, ability) gives the job that taught the ability; with it, the record's +6 and its current job (+3), JobRecord_FromJobId fills the row's job record at +80.
- V: the kind 17 branch reads the terrain table byte at 0x14033527B and uses it as the 16-bit key given to AbilityRow_FillFromKey (0x14033528E) and Ability_GetAuxRecord; its callers are sub_14022CBE4 (four sites) and EventMenu_NodeListTask (four sites).

## State touched

- Calls: [AbilityRow_FillFromKey](AbilityRow_FillFromKey.md), [Ability_GetAuxRecord](Ability_GetAuxRecord.md), [JobScreen_BuildLearnableList](JobScreen_BuildLearnableList.md), [JobRecord_FromJobId](JobRecord_FromJobId.md)

## Referenced by

- Observed behaviours: [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Name is ours (was sub_1403351FC). Four call sites in each caller.

## Open questions

? which screens the two callers' node lists are.
