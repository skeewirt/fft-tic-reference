# NameNumberReaders

- **Kind:** observed behaviour
- **Scope:** engine (every reader of the name number)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [CharaName_GetDisplayName](../functions/CharaName_GetDisplayName.md), [Unit_GetVoicePatternId](../functions/Unit_GetVoicePatternId.md), [UnitVoice_PlayForUnit](../functions/UnitVoice_PlayForUnit.md), [BattleVoice_AssignPatterns](../functions/BattleVoice_AssignPatterns.md), [VoicePattern_HasSpellMessage](../functions/VoicePattern_HasSpellMessage.md), [BattleMsg_AnnounceAction](../functions/BattleMsg_AnnounceAction.md), [UnitHelpMessage_PickLine](../functions/UnitHelpMessage_PickLine.md), [EventMessage_Scripted](../functions/EventMessage_Scripted.md), [SettlementCond_PartyHasCharacter](../functions/SettlementCond_PartyHasCharacter.md), [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md), [UnitWork_SetNameKey](../functions/UnitWork_SetNameKey.md), [Recruit_GenerateUnit](../functions/Recruit_GenerateUnit.md), [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md), [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md), [UnitWork_CopySaveFields](../functions/UnitWork_CopySaveFields.md), [BattleMsg_BuildArgs](../functions/BattleMsg_BuildArgs.md), [BattleMsg_ResolveEntry](../functions/BattleMsg_ResolveEntry.md), [TurnPanel_SetUnitPanel](../functions/TurnPanel_SetUnitPanel.md), [Battle_UnitStatusFill](../functions/Battle_UnitStatusFill.md), [Battle_TimelineRefresh](../functions/Battle_TimelineRefresh.md), [Errand_BuildBoard](../functions/Errand_BuildBoard.md), [PartyUnit_FillFromWork](../functions/PartyUnit_FillFromWork.md), [PartyUnit_FillFromWorkRecord](../functions/PartyUnit_FillFromWorkRecord.md), [sub_1402C1628](../functions/sub_1402C1628.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The name number (save record +0x230, battle unit +508, the row of the CharaName table) chooses the name shown, the voice, the unit's help line and some story tests; it is kept apart from the name text (save record +0xDC), and the CharaName row says which of the two is shown.

## Behavior

- V: shown name: CharaName_GetDisplayName(name number, name text) returns nothing for 0; when the row's byte +20 is set and the text is not empty it returns the text (cut to 16 or 8 characters by language), else the row's own name. Its 22 callers include the battle messages, the turn panel, the status and timeline panels, the errand board and the party record build.
- V: voice: Unit_GetVoicePatternId(job, name number) through BattleVoice_AssignPatterns, UnitVoice_PlayForUnit (join, refuse and other lines), VoicePattern_HasSpellMessage (the spell chant, BattleMsg_AnnounceAction) and UnitHelpMessage_PickLine (the Status screen's help line and the dismiss line); the job row's voice is skipped for name numbers 115, 117 and 118 unless the job is 0x82.
- V: help line: EventMessage_Scripted and an unnamed reader (sub_1402C0B7C) show the text 0xA000 + the name number, capped at 767.
- V: identity: SettlementCond_PartyHasCharacter matches a name number below 256 against a character byte; the join screen (AfterBattle_StoreUnits) refuses a monster whose name number is 117 when a monster record already holds 117.
- V: kept unique: UnitWork_SetNameKey and Recruit_GenerateUnit draw a generic name number (256 + 0..255 for a man, 512 + for a woman, 768 + for a monster) that no save record or battle unit of the same kind holds; a spawn entry's +2 or the entry data's chara_name column sets it otherwise (Unit_ApplySpawnRecord).
- V: copies: UnitWork_StoreToSaveSlot and UnitWork_CopySaveFields move it between the battle record (+508) and the save record (+0x230); sub_1402C1628 reads it for a unit detail panel.
- M (stock entry files): a story entry's name byte (+2) is in most entries the same number as its character byte (5, 30, 52, 15, 72, 162, 163 ...) or 255.
- I: a unit that takes a story character's name number takes that character's name (unless the row shows the text), voice set and help line, and counts as that character for the settlement condition, while every reader of the character byte still sees its own byte.

## Open questions

? the readers of the name number in the event scripts (the scripts were not walked).
