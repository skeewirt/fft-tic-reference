# UnitWork_SetNameKey

- **Address:** `0x140277CF0`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void UnitWork_SetNameKey(uint8_t *work, const uint8_t *overrideRow)`
- **Callers:** sub_1402760E8 (the end of Unit_BuildFromRecord, with the OverrideEntryData row)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets a unit's name key (work dword +508) and name string (work +332).

## Behavior

- V: a unit without a save record (work +2 == 0xFF): when an OverrideEntryData row is given and its dword +0x0C (column chara_name) is non-zero, work +508 = that dword; otherwise, when the name key is still 0xFF, it draws a random generic name key (256 + Rng(256) for work +6 bit 7, 512.. for bit 6, 768.. otherwise) that no save record (+0x22C) and no battle unit (+508, same gender bits) already uses.
- V: a unit with a save record: work +508 = save record dword +0x230 and work +332 = save record string +0xDC (64 bytes).
- V: clears work +475..+484.
- V (2026-12-13): for a unit without a save record the name string work +332 is emptied (its first byte set to 0), so the unit is shown by its name key's CharaName row.
- V (seen live 2026-12-13, Sand Rat's Sietch): a name written into an entry unit's +332 after the entries were placed was shown on the join screen's panel ('New Party Member') instead of the random generic name; Recruit then stored it into the new save record's name (+0xDC) and the 'has joined your party' line used it (the generic name rows show the unit's own string).
- M: every non-zero value of the OverrideEntryData chara_name column is a key of the CharaName table.
- V (2026-12-26): a kind has 256 random names, by the bits 0xE0 of +6. A name is drawn again until no save record and no battle record of that kind has it; the search has no other end (0x140277E4F). The game never comes near it: 54 save records and 21 battle records can hold 75 names.
- V (2026-12-26): the save's name is copied up to its end byte, 63 characters at most.

## Referenced by

- Called by: [sub_1402760E8](sub_1402760E8.md)
- Observed behaviours: [AUnitsNameIsReadToItsEndByte](../behaviors/AUnitsNameIsReadToItsEndByte.md), [NameNumberReaders](../behaviors/NameNumberReaders.md)

## Open questions

? what work +475..+484 holds.
