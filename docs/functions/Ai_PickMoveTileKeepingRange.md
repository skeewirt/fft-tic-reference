# Ai_PickMoveTileKeepingRange

- **Address:** `0x140321344`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_PickMoveTileKeepingRange(int distance)`
- **Callers:** Ai_PlanApproach, Ai_PlanKeepRange
- **Callees:** Ai_ChooseReachTile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Raises the distance the AI keeps from its target to at least 3 when it has a line or arc action.

## Behavior

- V: when the acting unit's target (profile +5) is on the other side and the unit has a line or arc action (profile +6 bit 0, set for flags4 bit 22 / 23), the distance argument passed to Ai_ChooseReachTile is raised to at least 3.
- I: purpose: keep the unit at a distance from which its line / arc action can reach.

## State touched

- Calls: [Ai_ChooseReachTile](Ai_ChooseReachTile.md)
- Reads: [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md)

## Referenced by

- Called by: [Ai_PlanApproach](Ai_PlanApproach.md), [Ai_PlanKeepRange](Ai_PlanKeepRange.md)

## Notes

Name is ours.

## Open questions

None recorded.
