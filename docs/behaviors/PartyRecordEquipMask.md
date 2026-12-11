# PartyRecordEquipMask

- **Kind:** observed behaviour
- **Scope:** engine (party menus, equipment)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [PartyUnit_FillFromWork](../functions/PartyUnit_FillFromWork.md), [Item_CanUnitEquip](../functions/Item_CanUnitEquip.md), [Item_CanUnitEquipPreview](../functions/Item_CanUnitEquipPreview.md), [EquipDetail_Refresh](../functions/EquipDetail_Refresh.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The equipment mask the party menus test an item against is a copy in the party record (+115..+119, 5 bytes, categories 0..39), filled from the unit work record whenever the party record is rebuilt; it already holds the job's mask and the categories the unit's equip abilities add.

## Behavior

- V (code): PartyUnit_FillFromWork (work record, party record, save record) copies work +82..+86 to party record +115..+119; no other function writes those bytes.
- V (code): Item_CanUnitEquip and Item_CanUnitEquipPreview point their bit readers (qword_143C49BF0 / qword_143C5C940) at party record +115, skip (item byte +5) bits and read one: the bit of the item's category.
- V (code): EquipDetail_Refresh's Eligible Jobs page does not read the party record: it tests each job row's own mask (job row byte (category >> 3) + 9, bit 0x80 >> (category & 7)).
- V (seen live 2026-12-10): setting or removing an Equip ability, or changing job, on the Status screen rebuilds the party record; the equipment list then follows the new mask, and an item the unit may no longer hold leaves the hand (a job change auto-equips the best item when that setting is on).

## Notes

Five bytes: a category of 40 or more has no bit in this mask or in the job rows'.

## Open questions

None recorded.
