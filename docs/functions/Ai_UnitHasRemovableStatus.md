# Ai_UnitHasRemovableStatus

- **Address:** `0x14038D614`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_UnitHasRemovableStatus(int unit, int status)`
- **Callers:** sub_14038D40C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether `unit` has `status`, not innate, and the acting unit's side can remove it.

## Behavior

- V: the status bit is set in the unit's statuses (+0x61..+0x65), clear in its innate statuses (+0x57..), and set in the survey's 'can remove' set dword_1418724EC.

## State touched

- Reads: [g_AiRemovableStatuses](../globals/g_AiRemovableStatuses.md)

## Notes

Name is ours.

## Open questions

None recorded.
