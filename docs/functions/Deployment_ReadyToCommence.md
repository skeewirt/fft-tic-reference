# Deployment_ReadyToCommence

- **Address:** `0x1401F5B64`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool Deployment_ReadyToCommence(void *state)`
- **Callers:** Deployment_ShowGuide
- **Callees:** Deployment_CountPlaced, SceneVar_Read, Deployment_CountUnitsInArea

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells the footer whether the battle may start.

## Behavior

- V: true when a unit is placed, group 1 holds one, and with two areas group 2 holds one or every listed unit is in group 1. It does not test the leader.

## State touched

- Calls: [Deployment_CountPlaced](Deployment_CountPlaced.md), [SceneVar_Read](SceneVar_Read.md), [Deployment_CountUnitsInArea](Deployment_CountUnitsInArea.md)

## Referenced by

- Called by: [Deployment_ShowGuide](Deployment_ShowGuide.md)

## Open questions

None recorded.
