# DoublehandHidesTheOtherHand

- **Kind:** observed behaviour
- **Scope:** engine (the equipment card, Fitting and combat sets: one weapon and Doublehand)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [Hands_IsTwoHandGrip](../functions/Hands_IsTwoHandGrip.md), [PartyUnit_FillFromWork](../functions/PartyUnit_FillFromWork.md), [PartyUnit_FillFromWorkRecord](../functions/PartyUnit_FillFromWorkRecord.md), [UnitEquipPanel_Refresh](../functions/UnitEquipPanel_Refresh.md), [UnitEquipPanel_StepCursor](../functions/UnitEquipPanel_StepCursor.md), [sub_140288788](../functions/sub_140288788.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit with Doublehand that holds one weapon fit for both hands gets one joined hand row on every equipment screen, so no second weapon or shield can be picked, although the equip rule would take it.

## Behavior

- V: the menu record's word +64 (Hands_IsTwoHandGrip on the two hand words with the unit's Doublehand bit, byte +366 bit 0x02) becomes the panel's hand-layout byte: rows 0 and 1 are drawn as one and the cursor skips the second.
- V: byte +366 is the unit's work record byte +154, where an innate ability and an equipped one set the same bits (0x01 Dual Wield, 0x02 Doublehand); seen live 2026-12-25: 3 for a Ninja with Doublehand equipped and for a job with innate Doublehand and Dual Wield equipped, both with +64 = 1 and one joined row.
- V: the equip rule (sub_140288788) does not look at Doublehand: a second weapon needs the Dual Wield bit and weapon flag 0x08 on both, a shield only a weapon without flag 0x01 (two-handed).
- V: the record's +64 is read by five functions: sub_1402C185C (into the request byte +695 the card is drawn from), EquipItemList_FillEntry and sub_1403331F8 (with +64 set and an empty left hand the right hand's item counts as the left hand's), CombatSet_Save (into the set's byte +463, the grip in the set's picture) and Party_ReturnHandItems (moves a lone left-hand item to the right).
- V: Party_SetSlotItem asks Hands_IsTwoHandGrip itself after a hand pick, so a lone weapon put into the left hand of a unit with Doublehand goes to the right hand.
- V: Fitting has cursors of its own: on the page (sub_14019C7A4) rows 0 and 1 are one stop while +695 of the card's copy of the request is set (card +2196 + 695, screen +7635); in the list of wares (sub_14019C4A4) the cursor changes hands only while +695 of the page's request (screen +8408 + 695 = +9103) is 0. The picture of the items tried on is a copy of the page's request with the new items (sub_14019C234, sub_1402D6FB8).
- V: Fitting writes a purchase into the hands without Party_SetSlotItem: sub_1402D6E14 (message 0x3D) takes the gil, settles the item words and calls Party_WriteBackAll.
- V (seen live 2026-12-25, a unit without Doublehand): when a second item is tried on in the same row, Fitting shows the row's number as the difference to the item tried on before (a Broadsword of 4 after a Dagger of 3 reads 1).
- V: so the order counts: with the shield in hand first both hands are full, +64 is 0 and the weapon can still be picked; with the weapon first the shield's row is gone.
- V (tested live 2026-12-25): with +64 at 0 for such a unit the second row opens, a second weapon or a shield is taken, and a battle decides Doublehand from the hands alone: the same attack read 30 with the other hand empty and 14 with a shield in it.

## Open questions

None.
