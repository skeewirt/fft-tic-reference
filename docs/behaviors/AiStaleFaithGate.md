# AiStaleFaithGate

- **Kind:** observed behaviour
- **Scope:** engine (enemy AI, command list build)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_ListUnitCommands](../functions/Ai_ListUnitCommands.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

When the AI lists a unit's usable abilities, its Atheist test reads the faith-based bit of whatever action was built last, not of the ability being listed.

## Behavior

- V: Ai_ListUnitCommands tests g_AiCurrentAction +14 & 0x04 (flags4 bit 10) at 0x140316F6B; neither it nor its caller sub_140316B04 builds the current action, so the record holds the action built before the list.
- I: a faith-based ability can be listed for an Atheist unit, and a plain one left out, depending on the action the AI looked at last; later tests (Ai_SurveyTargets, Ai_ActionWorthOnUnit) build the action again and apply the Atheist gate correctly.

## Open questions

? whether the wrong listing changes a choice in play (not tested live).
