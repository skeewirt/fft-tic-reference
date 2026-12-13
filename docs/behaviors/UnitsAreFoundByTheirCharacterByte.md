# UnitsAreFoundByTheirCharacterByte

- **Kind:** observed behaviour
- **Scope:** engine (lookups by character byte)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md), [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md), [EventRef_ResolveSlotForMessage](../functions/EventRef_ResolveSlotForMessage.md), [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md), [BattleMsg_Dispatch](../functions/BattleMsg_Dispatch.md), [SaveData_FindByCharacter](../functions/SaveData_FindByCharacter.md), [UnitWork_BuildFromGuestOrPartyRecord](../functions/UnitWork_BuildFromGuestOrPartyRecord.md), [SettlementCond_PartyHasCharacter](../functions/SettlementCond_PartyHasCharacter.md), [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md), [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [EventScript_Run](../functions/EventScript_Run.md), [EventPreviewUnit_StageSlot](../functions/EventPreviewUnit_StageSlot.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Several parts of the game find a unit by its character byte alone: scene scripts and battle conditions name story characters by it, a battle entry builds a party member from the first save record with its byte, a settlement condition and the join screen test whether the party holds it, and crystals pass the Squire group's abilities only between units with the same byte.

## Behavior

- V: Unit_FindByCharacter accepts 1..0x7F, 162 and 163 (anything else answers -1): the first battle unit in use with the byte (-3 when it is a crystal or a chest), else a battle unit with no slot whose state says it left (-2 / -3), else -4 when a save record holds the byte, else -5.
- V: EventRef_ResolveSlot and EventRef_ResolveSlotForMessage fall back to Unit_FindByCharacter for a reference of 1..73, 162 or 163 that no event unit number matches; BattleEventCond_Eval (condition 11) matches a unit by byte for 1..73.
- V: UnitWork_BuildFromGuestOrPartyRecord builds a spawn entry's unit from the guest record 50..53 with the same byte when the entry's bit 0x08 is set, else from the first live save record with the byte (SaveData_FindByCharacter).
- V: SettlementCond_PartyHasCharacter succeeds when a live save record has the byte, or (with the record not away and, in one language branch, not job 0x82) a name number whose low byte is the value and whose second byte is 0.
- V: the join screen (AfterBattle_StoreUnits) does not offer a story character whose byte a live save record already holds; event opcode 0x7A (EventScript_Run) removes the first live record 1..53 with the byte.
- V: Battle_PlaceEntryUnits, while the dword at 0x142FF9E2C is 1, tests whether a battle unit in use already has the entry's byte; an entry whose presence bits are 0 (normally left off the field) is then placed (the presence rule of that sheet).
- V: Unit_RollAbilityLearning (the crystal) walks job index 0 (the Squire group) only when the dead unit's byte equals the picker's, and names that job by the byte when it is below 0x80 or 162 / 163, else Squire.
- V: EventPreviewUnit_StageSlot, for event 281 and reference 25, takes the battle unit whose byte is 25.

## Open questions

None recorded.
