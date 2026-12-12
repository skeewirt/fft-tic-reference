# Party_FindItemWearer

- **Address:** `0x140289FAC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint16_t Party_FindItemWearer(uint8_t *out_kind, int item, uint8_t kind, const int16_t *skip, int skip_count)`
- **Callers:** EquipItemList_FillEntry, JobChange_FillUnitEntry, CombatSet_FreeItems, sub_1403358FC
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds a party unit wearing an item in one of its five equipment words, to take it from: the unit index (0xFFFF when none) and the slot kind in *out_kind.

## Behavior

- V: walks the party (count g_PartyUnitCount, g_PartyUnits) and each unit's words +84..+92 (kinds 0..4), skipping the selected unit's own word of `kind` and units whose byte +359 is set (a unit away on an errand: RosterCell_RefreshUnit draws it as away with its days left).
- V: a (unit, kind) pair listed in skip (skip_count pairs of int16) is passed over; among the rest the one with the lowest record word +0 wins, the selected unit's own other slots counted 10000 higher (so another unit is taken first).

## Referenced by

- Called by: [CombatSet_FreeItems](CombatSet_FreeItems.md), [EquipItemList_FillEntry](EquipItemList_FillEntry.md)

## Notes

Was sub_140289FAC. Read whole in IDA (2026-12-11). Only the five words are searched.

## Open questions

? what the record word +0 orders.
