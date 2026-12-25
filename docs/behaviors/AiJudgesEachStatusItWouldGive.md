# AiJudgesEachStatusItWouldGive

- **Kind:** observed behaviour
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_ActionWorthOnUnit](../functions/Ai_ActionWorthOnUnit.md), [Battle_AITurnRun](../functions/Battle_AITurnRun.md), [tbl_AiStatusValue](../globals/tbl_AiStatusValue.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Before the battle AI tries an action that gives statuses on a unit, Ai_ActionWorthOnUnit looks at each status byte: only a status the unit lacks and is not immune to counts, and some only in some states of the unit.

## Behavior

- V: candidates of byte k = the action's statuses, less the unit's effective ones (+0x61 + k) and its immunities (+0x5C + k). One candidate left after the byte's test makes the action worth a try.
- V: statuses 0..7: no further test. 12 Silence and 10 Blindness only on a unit the AI's survey finds acting in a way they hinder.
- V: 18 Reraise only below half HP; 17 Float only below 75 percent; 22 Toad only on the other side.
- V: 25 Regen only below half HP; 26 Protect, 27 Shell and 31 only below 75 percent; 28 Haste and 29 Slow not on a unit with Stop or Sleep.
- V: 32 Faith and 38 Reflect only below 75 percent.
- V: what the action is worth in the end is the simulated outcome's score, with tbl_AiStatusValue for each status a unit then has.

## Open questions

None recorded.
