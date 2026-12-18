# Ai_ReachWithinDistance

- **Address:** `0x140321540`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_ReachWithinDistance(int limit)`
- **Callers:** Ai_PlanApproach, Ai_PlanKeepRange
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the step's reach set the tiles of reach set 0 within a distance of the target; with none, a copy of set 0.

## Behavior

- V: returns 1 when any tile was within, 0 when the copy was made.

## Referenced by

- Called by: [Ai_PlanApproach](Ai_PlanApproach.md), [Ai_PlanKeepRange](Ai_PlanKeepRange.md)

## Open questions

None recorded.
