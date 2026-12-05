# AiDefensiveBuffNeed

- **Kind:** observed behaviour
- **Scope:** engine (enemy AI, one acting unit's turn)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_SurveyTargets](../functions/Ai_SurveyTargets.md), [Ai_DropUnneededStatusAction](../functions/Ai_DropUnneededStatusAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The AI drops its pure Protect, Shell, Reflect and Float actions for the turn when the other side has few actions those statuses would stop.

## Behavior

- V: Ai_SurveyTargets counts the hurting actions (flags4 bit 1) of the units on the other side, and among them those with flags4 bit 16 (physical), bit 17 (magical), bit 14 (reflectable) and element Earth.
- V: when a count is at most one eighth of all their hurting actions, Ai_DropUnneededStatusAction runs for Protect (26), Shell (27), Reflect (38) or Float (17); it marks unusable every command entry whose action only adds that one status (flags4 bit 4 alone among the kind bits).
- V: Float is dropped only when no hurting action has element Earth.

## Open questions

None recorded.
