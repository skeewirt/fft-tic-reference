# SlotIndexCarriersAreBytesAndFiveBits

- **Kind:** observed behaviour
- **Scope:** engine (battle unit slot index)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [TurnList_InsertEntry](../functions/TurnList_InsertEntry.md), [TurnList_Build](../functions/TurnList_Build.md), [Battle_TurnEngine](../functions/Battle_TurnEngine.md), [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [SceneUnits_SaveRestore](../functions/SceneUnits_SaveRestore.md), [Battle_RestoreSceneVars](../functions/Battle_RestoreSceneVars.md), [Action_BuildCurrentAction](../functions/Action_BuildCurrentAction.md), [Unit_SetTile](../functions/Unit_SetTile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The slot index of a battle unit is carried in bytes, in five bits beside flags (turn-order entry, mount link), in six bits of an AI command and in parallel 21-wide arrays, and several hundred instructions bound it by 20 or 21, so the table size is not one constant.

## Behavior

- V: 20 functions name the unit table's end (0x1418566E0), or the end plus a field offset, as a loop end (WalksOverTheUnitTableEndAtAFieldOffset); the end address is also a live dword of its own, kept by sub_140210AF0.
- M (a sweep of the code): about 500 instructions compare with or count to 20 / 21 records, in about 250 functions of the battle, interface, event, AI and drawing code. Not every 20 or 21 near the table is a slot bound.
- V: a battle turn-order entry is 4 bytes in a 40-entry list; byte 0 is the slot in bits 0..4 plus the flags 0x20, 0x40 and 0x80, and a slot of 31 ends the list, so slots 0..30 can be listed (record TurnListEntry).
- V: the mount link byte +0x1B4 keeps the other unit's slot in 5 bits beside two flags (BattleUnitMountLinkByte).
- V: an AI command entry's first word is the ability id in bits 0..9 and a unit slot in bits 10..15, read back by a signed shift (0x140320566, 0x14032056D), so slots 0..31 read as themselves.
- V: the slot byte at +1 and the index at +0x1BC of a unit record are single bytes. 0xFF at +1 means that nobody is in the record; +0x1BC keeps the record's number even then (EmptyUnitRecordsKeepTheirNumber).
- V: parallel arrays indexed by the record index are 21 wide (PerUnitArraysInGlobalMemoryAreTwentyOneWide, PerUnitArraysInsideBattleObjectsAreTwentyOneWide), among them the battle controller's 21 work holders of 136 bytes.

## Open questions

? per-unit stores reached only through a pointer in large functions that were read in part.
