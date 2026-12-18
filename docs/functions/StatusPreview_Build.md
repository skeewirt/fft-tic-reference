# StatusPreview_Build

- **Address:** `0x140335074`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `char *StatusPreview_Build(StatusPreview *rec, int set, char slot)`
- **Callers:** StatusPanel_ShowSlotDetail, sub_14033564C
- **Callees:** AbilityRow_FillFromKey, StatusPreview_FillAbilityRows, JobScreen_FindJobOfSkillset, JobRecord_FromJobId

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the Status screen's command preview of one ability slot: the command's own row, its action rows and the job record.

## Behavior

- V: AbilityRow_FillFromKey(rec + 1408, {set, kind 1}): the command's own row.
- V: for slot 5 (the job command) the count byte rec + 1580 = StatusPreview_FillAbilityRows(rec, the job word of qword_1407B2758, set); for any other slot with a set above 0 it is JobScreen_FindJobOfSkillset(rec, set, &job) (the job the secondary set belongs to); a set of 0 or below returns at once.
- V: then JobRecord_FromJobId(rec + 1488, {job, ...}) fills the job record of the preview.

## State touched

- Calls: [AbilityRow_FillFromKey](AbilityRow_FillFromKey.md), [StatusPreview_FillAbilityRows](StatusPreview_FillAbilityRows.md), [JobScreen_FindJobOfSkillset](JobScreen_FindJobOfSkillset.md), [JobRecord_FromJobId](JobRecord_FromJobId.md)

## Referenced by

- Called by: [EquipAbilityList_ShowEntryDetail](EquipAbilityList_ShowEntryDetail.md), [StatusPanel_ShowSlotDetail](StatusPanel_ShowSlotDetail.md)

## Notes

Name is ours (was sub_140335074).

## Open questions

None recorded.
