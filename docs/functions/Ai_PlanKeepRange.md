# Ai_PlanKeepRange

- **Address:** `0x14038CCF8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_PlanKeepRange(void)`
- **Callers:** sub_14038CA28, sub_14038CEC4
- **Callees:** Ai_FillDistances, Ai_ChooseReachTile, Ai_ReachWithinDistance, Ai_ReachChosenOnly, Ai_PickMoveTileKeepingRange

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The step that keeps the action's range: the distances from the target record, the step-0 tile within the range, reach set 1 within the range, reach set 2 a copy of set 0, the tile that keeps the range.

## Behavior

- V: a target that is the unit itself, or whose profile says so, leaves the distances 0.
- V: the range is the record's +14 or +15 for a unit target (by the unit's profile), else the unit's Move; with the mode 14 and a target farther than 2, 2.
- V: written to go on where it left off when it returned -1 (byte_141873063 set); in this version nothing below it returns -1 (record AiPlanningRunsToItsEnd).

## State touched

- Calls: [Ai_FillDistances](Ai_FillDistances.md), [Ai_ChooseReachTile](Ai_ChooseReachTile.md), [Ai_ReachWithinDistance](Ai_ReachWithinDistance.md), [Ai_ReachChosenOnly](Ai_ReachChosenOnly.md), [Ai_PickMoveTileKeepingRange](Ai_PickMoveTileKeepingRange.md)

## Referenced by

- Called by: [sub_14038CA28](sub_14038CA28.md), [sub_14038CEC4](sub_14038CEC4.md)

## Open questions

None recorded.
