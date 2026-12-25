# EventScriptsNameUnitsByARecordByte

- **Kind:** observed behaviour
- **Scope:** engine (event scripts, unit references)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md), [EventRef_ResolveSlotForMessage](../functions/EventRef_ResolveSlotForMessage.md), [ScenePreview_FindEntry](../functions/ScenePreview_FindEntry.md), [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md), [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [Battle_AddJoinedUnit](../functions/Battle_AddJoinedUnit.md), [Battle_BuildRosterTeam](../functions/Battle_BuildRosterTeam.md), [EventScript_Run](../functions/EventScript_Run.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An event script names a battle unit by the event unit number in record byte +0x191, not by its slot; the resolver turns it into the unit's drawing slot.

## Behavior

- V: order in EventRef_ResolveSlot: (1) when no record holds the number and it is a character number (1..73, 162, 163), that character's record is looked up and its number is used if it is 120..124; (2) 104 = the first of records 0..15 whose byte +5 has bit 0 or 1; 105 = the first drawn unit whose record byte +0x1B8 is not 0, else one of the numbers 1..3; (3) 100..103 = the event's drawing slots from g_EventCharaDrawSlots; (4) else the record that holds the number.
- V: the result is the drawing slot, 2000 for none.
- V: numbers given: an entry unit takes its entry's byte +0x20, or, when that is 0xFF, a counter going down from 0xFE (Battle_PlaceEntryUnits); a party unit added by Battle_AddJoinedUnit takes its character byte when that is 1..3, else 120; the numbering after the deployment's commence check counts the placed units up from 120.
- V: several units can hold one number (every joiner built by Battle_AddJoinedUnit starts at 120); ScenePreview_FindEntry takes the first record on the field that holds the number.
- V: a few stock instructions name records by fixed number instead: opcode 0x43 modes 13, 15, 16 and 17 copy one record's look bytes to another or give a drawn unit another record's look (records 1..4, 7 and 8; see EventScript_Run).

## Open questions

None recorded.
