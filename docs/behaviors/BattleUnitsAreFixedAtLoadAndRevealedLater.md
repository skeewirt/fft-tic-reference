# BattleUnitsAreFixedAtLoadAndRevealedLater

- **Kind:** observed behaviour
- **Scope:** engine (battle unit records over a battle)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [BattleUnit_RevealOnField](../functions/BattleUnit_RevealOnField.md), [ScenePreview_ShowEntry](../functions/ScenePreview_ShowEntry.md), [ScenePreview_ClaimForUnit](../functions/ScenePreview_ClaimForUnit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle's unit records are set at load (the 16 entries) and at deployment (the party); afterwards event scripts only reveal records that are off the field and take units off, so the most units a battle can show is bounded by its entry list plus the party. Each entry's presence bits say how it starts.

## Behavior

- V: presence (entry byte +24 & 0xC0, applied by Battle_PlaceEntryUnits): 0x80 placed; 0x40 placed or not by one random bit; 0x00 built but left off the field (parked: no look queued); 0xC0 built and its look queued but not placed and not counted (drawn, not on the field). An OverrideEntryData row's Present column replaces the bits unless it is 255.
- V: the exact load order per entry (Battle_PlaceEntryUnits): an empty entry (byte 0 = 0) gets slot 0xFF and on-field 0xFF; otherwise the record is built; a parked entry (0x00, or 0x40 losing its random bit) gets slot 0xFF and on-field 0 and is checked against nothing; a placed (0x80, 0x40 winning) or hidden (0xC0) entry is checked in order: Unit_CheckSpawnTile (fail: slot 0xFF, on-field 0xFF), then the sprite budget EntryUnits_CheckLookBudget(9 - variable 57) (fail: slot 0xFF, on-field 0 = parked), then a hidden entry has its look queued without being counted, and a placed entry is kept and its look queued only while the kept count is below 16 - variable 57 (else slot 0xFF, on-field 0xFF).
- V: so the sprite budget counts placed and hidden entries, the unit budget counts placed entries only, and parked entries are counted by neither; an entry the sprite budget refuses becomes parked (on-field 0), which BattleUnit_RevealOnField accepts, so a script can later bring it in.
- V: BattleUnit_RevealOnField is the only code found that puts an existing off-field record on the field; ScenePreview_ShowEntry also queues the look of a parked record (a new scene unit), ScenePreview_ClaimForUnit takes a drawn but unplaced one.
- V (seen live, random battle at Mandalia Plain, entry key 165): the 9 entries are entry 0 placed (0x80) and entries 1..8 random (0x40), in pairs that share a tile; 3 stood on the field (records 0, 1, 7), records 2..6 were built and left off (no scene unit), and record 8 was dropped (+0x1B5 = 0xFF). Only the 3 placed records had scene units (3 of 16), and the look pool held 2 records.
- I: record 8 was dropped because record 7, its pair, had taken the tile (Unit_CheckSpawnTile refuses a tile held by a lower record); not traced.
- M: key 432 (events 284..287) places entries 0..4, parks 5..8 (0x00) and builds 9..11 drawn but unplaced (0xC0); its override rows keep those bits (Present 255).
- V (seen live 2026-12-08, a random battle at the Siedge Weald, entry key 25): an entry built off the field (presence 0x00, event unit 200, tile (6, 9)) in record 15 came onto the field when an event ran ShowPreviewUnit 200 1 then WaitForEffectPending (opcodes 0x45, 0x48) during the enemies' opening turns: slot byte 15, on-field 1, a scene unit (SceneObject_FindByUnitIndex(15) not null), CT 0, in the turn order; a few rounds later the turn engine picked it (phase 1, CT 100) and the AI moved it to (5, 9). It was not drawn (only its marker showed): its scene object's words +0x0E and +0x1F8 stayed 0.
- V (seen live 2026-12-08, same kind of battle): opcode 0x45 with operand 3 = 1 on a unit that has no scene unit only calls ScenePreview_ShowEntry; the unit is drawn once ScenePreview_ClaimForUnit sets its scene object's words +0x0E and +0x1F8 to 1: writing the two words by hand drew such a unit at once, and opcode 0x44 (ScenePreview_ClaimForUnit on the unit) run after WaitForEffectPending drew another (a look no other unit of the battle had).
- M (census of the stock enhanced scripts, walked with the game's instruction lengths): 211 uses of opcode 0x45, 182 with operand 3 = 1, of which 160 are followed later in the same script by opcode 0x44 on the same unit id.
- ?: which event commands reveal which entries in each battle, and when (the event files hold more blocks than the main script; their layout is not decoded).

## Open questions

? the event file layout beyond the main script; ? the opcode that owns the take-off case at 0x14023BFA0.
