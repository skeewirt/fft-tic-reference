# Party_JoinFlaggedUnits

- **Address:** `0x140227458`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void Party_JoinFlaggedUnits(char guests_only)`
- **Callers:** EventScript_Run
- **Callees:** ScenePreview_FindEntry, sub_1402C8010, UnitWork_StoreToSaveSlot, SaveRecord_StampJoinOrder

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores in the party, at once, every battle unit that is marked to join and is not yet in it (event instruction 0x43 with 1).

## Behavior

- V: walks the battle records 0..20; takes a unit that ScenePreview_FindEntry finds by its event unit number at its own index, whose +2 (save number) is 0xFF or whose character byte is 1..3, and whose +6 has bit 0x10; with an argument that is not 0 only units with the guest bit (0x01).
- V: for each: sub_1402C8010 on the index sells the gear the party already has 100 of, UnitWork_StoreToSaveSlot stores it with the guest bit, SaveRecord_StampJoinOrder gives the record its join order.
- V: the join mark and the save number of the battle record stay as they were, so a later AfterBattle_StoreUnits of the same battle takes the unit again.
- I: a generic unit joined this way and still present when a battle is won is listed for the join screen again.
- V: instruction 0x43 with 1 is skipped while event variable 508 is set. Before event 78 it first gives the new game's starting items and passes a stored flag (New Game+) as the argument; from event 78 on it passes 0.
- V (data): the stock scripts 8 and 467 use it; no stock script uses both it and the join screen (instruction 0x78, mode 7).
- V (2026-12-26): it takes a unit's event number (+401) and looks the record up again by it: of two units with the same number only the first is ever found, so the second is passed over.

## State touched

- Calls: [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [sub_1402C8010](sub_1402C8010.md), [UnitWork_StoreToSaveSlot](UnitWork_StoreToSaveSlot.md), [SaveRecord_StampJoinOrder](SaveRecord_StampJoinOrder.md)

## Open questions

None recorded.
