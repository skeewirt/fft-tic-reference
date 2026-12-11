# PartyUnit_CopyToScratch

- **Address:** `0x140289894`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void *PartyUnit_CopyToScratch(short index)`
- **Callers:** JobScreen_RefreshAfterChange, PartyUnit_ReloadEquipment, JobChange_FillUnitEntry, sub_1402C20F0, sub_1402D7640
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies party record `index` (g_PartyUnits[index], 640 bytes) whole into the scratch party record that g_PartyUnitScratch points at. The menus use the copy as the unit's state before a change (job change, equipment) to compare against.

## Behavior

- V: copies 5 x 128 bytes from g_PartyUnits[index] to [g_PartyUnitScratch] and returns the end of the copy.
- V: the copy includes the equipment mask at +115..+119, so the scratch record's mask is the unit's without a call to PartyUnit_FillFromWork or PartyUnit_FillFromWorkRecord.
- V (seen live 2026-12-10): opening a unit's Status from the battle deployment carousel read the equipment mask of the scratch record (Item_CanUnitEquip's bit reader pointed at scratch +115).

## Notes

The scratch record is unk_143749CA0 (g_PartyUnitScratchRecord); the sort of the party list (sub_140285C30) sets the pointer.

## Open questions

? which of the callers' mask reads on the scratch record decide anything the player sees.
