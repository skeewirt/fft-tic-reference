# JobScreen_FindJobOfLearnedAbility

- **Address:** `0x140367980`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `int16_t JobScreen_FindJobOfLearnedAbility(int64_t key, int ability)`
- **Callers:** StatusPanel_ShowSlotDetail
- **Callees:** sub_14028A8B0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The job whose learned rows list an ability, for one ability tab of the selected party unit (used when the Status panel shows an equipped ability).

## Behavior

- V: it clears a 146-row stack list (word 0 = 0, word 1 = -1 per 8-byte row) and fills it with sub_14028A8B0(key, low byte of key - 1, list, mode 1, no sort): the learned abilities of that tab over the unit's job and jobs 75..92.
- V: it returns word 0 (the job) of the first row whose word 1 equals the ability, or 0 when no row does (or the list is empty).

## State touched

- Calls: [sub_14028A8B0](sub_14028A8B0.md)

## Notes

Name is ours (was sub_140367980). The 146 rows are a stack frame; sub_14028A8B0 writes as many rows as it builds.

## Open questions

None recorded.
