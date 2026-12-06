# JobScreen_IsInnateAbility

- **Address:** `0x140289F4C`
- **Area:** [Job data](../areas/job-data.md)
- **Prototype:** `bool JobScreen_IsInnateAbility(int16_t job, int16_t ability)`
- **Callers:** sub_14028A8B0
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether a job has an ability innate, for the job screen's ability rows (sub_14028A8B0 marks such a row).

## Behavior

- V: job 15 answers 1 for abilities 470, 473, 477 and 478; job 75 for 474, job 78 for 472, job 84 for 473, job 89 for 477; every other pair answers 0.
- V: sub_14028A8B0 calls it for each row with the job word at the party record's +36 and the row's ability id; a row it answers 1 for gets 0x800 in modes 4, 5 and 6 and 0x4000 in the other modes, ORed into the row's ability word.

## Notes

Name is ours (was sub_140289F4C). The pairs are immediates in the code, not a table. The marks 0x800 and 0x4000 are the caller's (sub_14028A8B0), not constants of this function.

## Open questions

None recorded.
