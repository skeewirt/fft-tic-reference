# AbilityRow_FillFromKey

- **Address:** `0x1400FB8E4`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `char *AbilityRow_FillFromKey(AbilityRow *row, const RowKey *key)`
- **Callers:** sub_1400FBA58, JobScreen_ShowJobAbilities, sub_1402C185C, StatusPreview_Build, sub_140335140, sub_1403351FC, JobChange_FillUnitEntry, StatusPreview_FillAbilityRows, EquipAbilityList_FillEntry
- **Callees:** JobCommandTable_GetRow, AbilityTable_GetRow, sub_14002620C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the name part of an 88-byte display row from a key {16-bit id, kind byte}: an ability, or a job command when the kind byte is set.

## Behavior

- V: row +72 = the key's kind byte, row +64 = the id (the 16-bit id widened with its sign).
- V: the table row comes from JobCommandTable_GetRow(id) when the kind byte is not 0, else from AbilityTable_GetRow(id).
- V: when a table row is found: row +68 = the table row's dword +4, and the text at the table row's own offset (+8) is copied into row +0 (64 bytes, at most 63 characters); with no table row the row keeps its old text.
- V: it writes nothing past row +72; the callers that build ability lists put their own flags at +80 / +81.

## State touched

- Calls: [JobCommandTable_GetRow](JobCommandTable_GetRow.md), [AbilityTable_GetRow](AbilityTable_GetRow.md), [sub_14002620C](sub_14002620C.md)

## Referenced by

- Called by: [AbilityCard_FillRow](AbilityCard_FillRow.md), [AbilityRow_FillFixedOrTerrain](AbilityRow_FillFixedOrTerrain.md), [CommandCard_Fill](CommandCard_Fill.md), [EquipAbilityList_FillEntry](EquipAbilityList_FillEntry.md), [StatusPreview_Build](StatusPreview_Build.md), [StatusPreview_FillAbilityRows](StatusPreview_FillAbilityRows.md)

## Notes

Name is ours (was sub_1400FB8E4). RowKey is 3 bytes: the id word and the kind byte.

## Open questions

None recorded.
