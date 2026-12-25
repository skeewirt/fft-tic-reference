# g_AiPlanTargetUnits

- **Kind:** global
- **Address:** `0x14187232D`
- **Type:** `battle ai`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

byte[21], one per battle unit record: the units the plan in hand weighs and aims at (1 = a target): Ai_PlanStart marks the units that are not out (sub_140321704) nor held (sub_14038E07C), Ai_PlanActionTargets overwrites it from g_AiKeptUnits at each action and narrows it per pass, and the aim builders (Ai_BuildTargetTileMasks) place the action's tiles around the units it marks.

## Referenced by

- Observed behaviours: [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md)

## Open questions

None recorded.
