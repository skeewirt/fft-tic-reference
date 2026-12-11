# UnitWork_BuildPreview

- **Address:** `0x140275EF4`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int64_t UnitWork_BuildPreview(uint8_t *work, unsigned int record, int16_t job, const uint16_t *items, const uint8_t *abilities)`
- **Callers:** PartyUnit_BuildPreviewStats
- **Callees:** UnitWork_PackJobLevels, Unit_BuildJobUnlockMask, UnitWork_CopySaveFields, Item_GetRecord, UnitWork_ApplyJobRow, Unit_BuildAbilityBits, Unit_ComputeStats, Unit_ApplyEquipAbilities, sub_1402760E8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a 512-byte unit work record from a party save record with a different job, equipment or ability words put in first: the what-if build the menus use to preview a change.

## Behavior

- V: returns -1 for a record index of 54 or more or a record whose +1 is 0xFF; otherwise packs the job levels and rebuilds the record's unlock mask (+47..+49) as UnitWork_BuildFromSave does, clears the same work fields and sets work +2 = the record index.
- V: copies the save fields (UnitWork_CopySaveFields), then a job of 0 or more replaces work +3.
- V: with items given: five words (right hand, left hand, head, body, accessory); each hand word goes to the shield slot (+34 / +38) when its item record's +5 is 19, else the weapon slot (+32 / +36), the empty hands being 0xFF; head, body and accessory go to +26, +28, +30 (0xFF for 0).
- V: with abilities given: +2 is the second command (work +19), the words +4, +6, +8 the reaction, support and movement (work +20, +22, +24).
- V: then the same derivation as a save build: UnitWork_ApplyJobRow, Unit_BuildAbilityBits, Unit_ComputeStats, Unit_ApplyEquipAbilities and sub_1402760E8 (equipment, attributes, Move / Jump bonuses, name key); returns 0.

## State touched

- Calls: [UnitWork_PackJobLevels](UnitWork_PackJobLevels.md), [Unit_BuildJobUnlockMask](Unit_BuildJobUnlockMask.md), [UnitWork_CopySaveFields](UnitWork_CopySaveFields.md), [Item_GetRecord](Item_GetRecord.md), [UnitWork_ApplyJobRow](UnitWork_ApplyJobRow.md), [Unit_BuildAbilityBits](Unit_BuildAbilityBits.md), [Unit_ComputeStats](Unit_ComputeStats.md), [Unit_ApplyEquipAbilities](Unit_ApplyEquipAbilities.md), [sub_1402760E8](sub_1402760E8.md)

## Referenced by

- Called by: [PartyUnit_BuildPreviewStats](PartyUnit_BuildPreviewStats.md)
- Observed behaviours: [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md)

## Notes

Was sub_140275EF4 (its hand-written sheet is replaced by this one: it read the arguments as a job row and an output record). Whole function read (500 bytes).

## Open questions

None recorded.
