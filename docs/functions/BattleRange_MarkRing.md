# BattleRange_MarkRing

- **Address:** `0x14027FE20`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleRange_MarkRing(const void *action)`
- **Callers:** sub_14020A7F0, sub_14020AD64, BattleTarget_AnswerStep, BattleAction_BuildUnitRequest, sub_14030D0E4, sub_14030D1CC, sub_140389D84, sub_14038C47C
- **Callees:** memcpy, sub_14027F5B4, sub_14041FAE0, sub_14027F270, sub_14027FD2C, Item_GetRecord, AbilityAction_GetRecord, sub_14027F974

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks the outer ring of tiles an action can reach, from the twenty-byte action block, and returns the range value the range display uses.

## Behavior

- V: it copies the twenty-byte action block into a stack buffer and takes the acting unit slot from its first byte.
- V: a slot above 0x14, or a unit whose marker byte +1 is 0xFF, makes it return without marking.
- V: the command byte at action +1 is looked up in the command-kind table at 0x14067E010 and the switch selects the range source for that kind.
- V: for the item and throw kinds the range comes from the item record and Item_GetRecord, not from an action row.
- V: for the ability kinds it reads the action record through AbilityAction_GetRecord and copies the range, area and vertical fields into the ring buffers.
- V: sub_14027F270 supplies the tile set, sub_14027FD2C and sub_14027F974 the inner and outer expansions, and 0x14041FAE0 sets the tiles in the cursor mask.
- V: the ability id is compared with the 0x170 boundary at the gate named battle_ring_range.
- I: this is the ring preview only; the filled effect area is produced by the companion BattleRange_ApplyShape and BattleRange_MarkArea.
- V: the return value is a status, not a range: 2 (record byte +3 bit 0x02, range 0 and no bit 0x20; tests at 0x14027FF90 and 0x14027FF9F) = no tile is chosen, the action goes straight to its confirmation; 3 = no tile can be chosen; 1 = a tile is chosen and the aim stays on it (record byte +4 bit 0x10, or the unit is a Toad: 0x14027FFC9, 0x14027FFCF); 0 = a tile is chosen, and with a unit on it the player is asked whether to aim at the unit or the tile (BattleTarget_AskAnchor picks the prompt by this value); -1 = no such action.
- V: for command kind 4 (the terrain command, command 17) the ability is the byte tbl_TerrainProperties[tile kind] of the acting unit's tile (read at 0x14027FEDA; kind = tile byte 0 & 0x3F); an id of 0x170 or more is rejected, the ability's action record is fetched and its flag bytes decide whether the ability needs no target, and the id is stored as the ability word of the 20-byte action block before the area is marked (store at 0x14027FFB1).

## State touched

- Calls: [sub_14027F270](sub_14027F270.md), [Item_GetRecord](Item_GetRecord.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [sub_14027F974](sub_14027F974.md)
- Reads: [g_CurrentActionBlock](../globals/g_CurrentActionBlock.md)

## Referenced by

- Appears in flows: [GeomancyCommandFromMenuToResolution](../flows/GeomancyCommandFromMenuToResolution.md)
- Called by: [Ai_TryTargetTile](Ai_TryTargetTile.md), [BattleAction_BuildUnitRequest](BattleAction_BuildUnitRequest.md), [BattleTarget_AnswerStep](BattleTarget_AnswerStep.md), [Battle_StoreActionForMimics](Battle_StoreActionForMimics.md), [sub_14020A7F0](sub_14020A7F0.md)
- Observed behaviours: [AbilityActionFlagBits](../behaviors/AbilityActionFlagBits.md), [ActionReachByCommandKind](../behaviors/ActionReachByCommandKind.md), [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md), [TerrainTableOnlyTheHarmfulBitIsRead](../behaviors/TerrainTableOnlyTheHarmfulBitIsRead.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Whole function read (454 bytes); the eight call sites are the AI, preview and command paths.

## Open questions

None recorded.
