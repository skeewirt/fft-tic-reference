# g_AiKeptUnits

- **Kind:** global
- **Address:** `0x141872318`
- **Type:** `battle ai`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

byte[21], one per battle unit record: the units the AI's actions are aimed against for the plan in hand (1 = kept), built by Ai_BuildKeptUnits; Ai_PlanActionTargets copies it over g_AiPlanTargetUnits at the start of every action, and sub_140388EB4 reads it.

## Referenced by

- Observed behaviours: [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md)

## Open questions

None recorded.
