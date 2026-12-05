# Ai_DropUnneededStatusAction

- **Address:** `0x140320490`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Ai_DropUnneededStatusAction(AiCommandEntry *entry, int status)`
- **Callers:** Ai_SurveyTargets
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks an AI command entry unusable when its action only adds one status and that status is `status`.

## Behavior

- V: it calls nothing; it tests the action its caller built in g_AiCurrentAction: +13 & 0x1E == 0x10 (adds statuses, none of hp / mp / default worth / cancel), +13 & 0x60 == 0, +13 sign clear; and the status set (+8..+12) holds only `status`.
- V: when all hold it clears the entry's usable bit (entry +3 &= 0x7F).
- V: Ai_SurveyTargets calls it with 27 (Shell), 26 (Protect), 38 (Reflect) and 17 (Float) when, among the enemies' hurting actions, those with flags4 bit 17 (magical), bit 16 (physical), bit 14 (reflectable) or element Earth (action +17 & 8) are at most one eighth (Float: none).

## State touched

- Reads: [g_AiCurrentAction](../globals/g_AiCurrentAction.md)
- Writes: [g_AiCommandTable](../globals/g_AiCommandTable.md)

## Referenced by

- Called by: [Ai_SurveyTargets](Ai_SurveyTargets.md)
- Observed behaviours: [AiDefensiveBuffNeed](../behaviors/AiDefensiveBuffNeed.md)

## Notes

Name is ours. Behaviour: AiDefensiveBuffNeed.

## Open questions

None recorded.
