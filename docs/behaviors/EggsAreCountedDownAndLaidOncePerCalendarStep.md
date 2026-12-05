# EggsAreCountedDownAndLaidOncePerCalendarStep

- **Kind:** observed behaviour
- **Scope:** engine (Egg table, save records)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Party_EggUpkeep](../functions/Party_EggUpkeep.md), [UnitSaveRecordEggFields](../structs/UnitSaveRecordEggFields.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Once per calendar step every egg record counts down and hatches at 0; then a random roll may add a new egg from a monster parent.

## Behavior

- V: every egg record counts down the low nibble of +5 and hatches at 0.
- V: then a random byte decides whether a new egg appears: below 6 -> Egg job_3 (+0x10), 6..15 -> job_2 (+0xC), 16..31 -> job (+8), otherwise none.
- V: the parent is a random monster whose Job-en egg (+52) names the Egg row; the new egg hatches after 2..hatch_days_max steps.
- I: a step is a day (the caller is the calendar step that ticks the tracked dates and birthdays).

## Open questions

None recorded.
