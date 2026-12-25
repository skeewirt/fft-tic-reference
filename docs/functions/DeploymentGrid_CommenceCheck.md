# DeploymentGrid_CommenceCheck

- **Address:** `0x1401EE890`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int DeploymentGrid_CommenceCheck(uint8_t *grid)`
- **Callers:** sub_1401F16F4, sub_1401F22D0
- **Callees:** SceneVar_Read, Deployment_SelectArea, Deployment_CountPlaced, Deployment_CountUnitsInArea, BattleMsg_SetKind1

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Decides whether the deployment screen may start the battle with the units placed: returns a result code, 1 meaning go.

## Behavior

- V: returns 0 when the capacity (dword at +64) is not 1..5; 3 when Deployment_CountPlaced finds nothing placed.
- V: reads the number of deployment areas (scene variable 52), takes the area sizes through Deployment_SelectArea(0) and, for two areas, (1), and asks Deployment_CountUnitsInArea per area; an area with no unit sends a kind-1 battle message and returns 6; with two areas and the second one empty it sends the message with 7 or 8 depending on how the counts compare.
- V: scans the placed party indices (dword array at +68): an entry below -1 returns 0; an entry equal to 0 (party member 0) sets a flag.
- V: returns 1 when scene variable 511 is 0 or party member 0 is placed, otherwise 2 (Ramza must be deployed).
- V: the answers: 3 nothing placed (notice 113); 6 group 1 empty (120); 7 group 2 empty and more units listed than group 1 takes (121); 8 group 2 empty and not every listed unit in group 1 (124); 2 the leader is missing (112).
- V: group 2 may stay empty when every listed unit stands in group 1.
- V: UIAnnounce row 120 points at the "Remaining" line.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [Deployment_SelectArea](Deployment_SelectArea.md), [Deployment_CountPlaced](Deployment_CountPlaced.md), [Deployment_CountUnitsInArea](Deployment_CountUnitsInArea.md), [BattleMsg_SetKind1](BattleMsg_SetKind1.md)

## Referenced by

- Called by: [Deployment_HandleInput](Deployment_HandleInput.md), [Deployment_StepState](Deployment_StepState.md)
- Observed behaviours: [DeploymentAcceptsOneToFivePlacedUnits](../behaviors/DeploymentAcceptsOneToFivePlacedUnits.md), [DeploymentPlacedIndicesReaders](../behaviors/DeploymentPlacedIndicesReaders.md), [DeploymentStateLayout](../behaviors/DeploymentStateLayout.md), [ScenarioRamzaRequiredRule](../behaviors/ScenarioRamzaRequiredRule.md), [TwoDeploymentAreasShareOneCapacity](../behaviors/TwoDeploymentAreasShareOneCapacity.md)

## Open questions

None recorded.
