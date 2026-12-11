# PartyRecordEquipMask

- **Kind:** observed behaviour
- **Scope:** engine (party menus, equipment)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [PartyUnit_FillFromWork](../functions/PartyUnit_FillFromWork.md), [Item_CanUnitEquip](../functions/Item_CanUnitEquip.md), [Item_CanUnitEquipPreview](../functions/Item_CanUnitEquipPreview.md), [EquipDetail_Refresh](../functions/EquipDetail_Refresh.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The equipment mask the party menus test an item against is a copy in the party record (+115..+119, 5 bytes, categories 0..39), filled from the unit work record whenever the party record is rebuilt (two functions do it); it already holds the job's mask and the categories the unit's equip abilities add.

## Behavior

- V (code): two functions write party record +115..+119, both from work +82..+86: PartyUnit_FillFromWork (work record, party record, save record; the party menus) and PartyUnit_FillFromWorkRecord (work record, party record; the battle side's party-shaped copies of battle records).
- V (code): Item_CanUnitEquip and Item_CanUnitEquipPreview point their bit readers (qword_143C49BF0 / qword_143C5C940) at party record +115, skip (item byte +5) bits and read one: the bit of the item's category.
- V (code): EquipDetail_Refresh's Eligible Jobs page does not read the party record: it tests each job row's own mask (job row byte (category >> 3) + 9, bit 0x80 >> (category & 7)).
- I (code): PartyUnit_WriteBackToSave ends with PartyUnit_FillFromWork, so a change the menus write back (an ability word, a job) refills the party record and its mask before the equipment list is built again.

## Notes

Five bytes: a category of 40 or more has no bit in this mask or in the job rows'.

## Open questions

None recorded.
