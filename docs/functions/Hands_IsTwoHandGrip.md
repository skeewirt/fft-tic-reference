# Hands_IsTwoHandGrip

- **Address:** `0x140284998`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `uint32_t Hands_IsTwoHandGrip(const int16_t *hands, int doublehand)`
- **Callers:** PartyUnit_FillFromWork, PartyUnit_ReloadEquipment, ShopEntry_Fill, Party_SetSlotItem, sub_1402D5CC4, sub_1402D6914, sub_1402D6FB8, sub_1402D7280, sub_140333FE0, sub_14036AC74, sub_14036C320
- **Callees:** Item_IsInCategory, Item_GetWeaponRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a pair of hand words holds one weapon gripped with both hands: a two-handed weapon, or with the Doublehand flag a weapon that may be held in both hands.

## Behavior

- V: hands[0] / hands[1] are the right / left hand words (a menu record's +84 / +86). Both set, or both empty: 0.
- V: the one item (masked to 0x3FF) must be a weapon (Item_IsInCategory(id, 0)); then 1 when its weapon record's byte +1 has 0x01 (two-handed), or doublehand is non-zero and the byte has 0x04; else 0.
- V: PartyUnit_FillFromWork stores the result in the menu record's word +64 (the grip), with doublehand = the record's byte +366 & 2; the equip setter (Party_SetSlotItem) calls it after a hand pick and, when it answers 1 with a left-hand item, moves the item to the right hand.
- V: with +64 set and the left hand empty, the left hand's list compares its rows with the right hand's item (EquipItemList_FillEntry); seen live 2026-12-11: the left hand's list marked the right hand's shield as equipped and offered Remove on it.
- V (2026-12-25): every caller gives the unit's Doublehand bit whatever its Dual Wield bit (0x01 of the same byte) says, so a unit with both abilities that holds one weapon answers 1. See record DoublehandHidesTheOtherHand.

## State touched

- Calls: [Item_IsInCategory](Item_IsInCategory.md), [Item_GetWeaponRecord](Item_GetWeaponRecord.md)

## Referenced by

- Called by: [Party_SetSlotItem](Party_SetSlotItem.md)
- Observed behaviours: [DoublehandHidesTheOtherHand](../behaviors/DoublehandHidesTheOtherHand.md)

## Notes

Was sub_140284998. Read whole in IDA (2026-12-11).

## Open questions

None recorded.
