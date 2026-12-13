# AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags

- **Kind:** observed behaviour
- **Scope:** engine (end of a battle)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md), [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md), [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md), [OverrideEntry_FillUnitEntry](../functions/OverrideEntry_FillUnitEntry.md), [Battle_BuildEntryUnits](../functions/Battle_BuildEntryUnits.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

At the end of a battle AfterBattle_StoreUnits decides which battle units go into the save's unit records. Byte +6 of a battle unit carries two of the flags: bit 0x10 (copied from byte +1 of its 40-byte spawn entry) or the Traitor status makes a unit with no save record a candidate; with bit 0x01 as well it is stored at once as a guest record (50 to 53), otherwise it is listed for the 'New Party Member' screen. A story character (character byte below 0x80) is listed only when no live save record holds the same character byte.

## Behavior

- V: Unit_ApplySpawnRecord copies spawn entry +1 into unit +6, replacing its top three bits by the character byte's kind (0x80 for 0x80, 0x40 for 0x81, 0x20 for 0x82).
- V: OverrideEntry_FillUnitEntry sets only bit 0x08 of spawn entry +1 (the from_guest_record column); bits 0x10 and 0x01 come from the battle's entry block (Battle_BuildEntryUnits: Battle_GetEntryBlock, then the OverrideEntryData rows over it).
- V: first pass, for each live save record in a battle: a unit stored with bit 0x01 of +6 clear and a save record of 50 or above has that record emptied (+1 = 0xFF); a unit with bit 0x01 set, or a record below 50, is written back by UnitWork_StoreToSaveSlot with bit 0x01 as its guest argument. The character bytes 1 to 3 (the leader) always take this path with the argument 0.
- V: second pass, for each battle unit with no save record (+2 = 0xFF) and a character byte outside 1 to 3: with +6 bit 0x10 or the Traitor status (+0x62 bit 0x40): bit 0x01 set -> stored at once (UnitWork_StoreToSaveSlot with the guest argument 1); otherwise its +6 bits 0x01 and 0x08 are cleared and it is listed for the join screen (dword_14376CD40), except a story character whose character byte a live save record already holds, and a monster (0x82) whose dword +508 is 117 when a live save record of a monster holds 117 at its dword +560 (what 117 names was not read).
- I: bit 0x01 marks a guest (a unit kept in the records 50 to 53 between battles) and bit 0x10 a unit the battle offers or keeps; not yet seen in play which stock entries carry them.

## Open questions

? which stock battle entries carry spawn bits 0x10 and 0x01 (a census of the entry blocks); ? whether a story character's guest and party versions use different character bytes.
