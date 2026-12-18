# Ai_ReachChosenOnly

- **Address:** `0x14038DB1C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_ReachChosenOnly(void)`
- **Callers:** Ai_PlanApproach, Ai_PlanKeepRange, sub_14038D65C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the step's reach set its chosen tile and the unit's own tile only.

## Behavior

- V: returns the unit's y.

## Referenced by

- Called by: [Ai_PlanApproach](Ai_PlanApproach.md), [Ai_PlanKeepRange](Ai_PlanKeepRange.md)

## Open questions

None recorded.
