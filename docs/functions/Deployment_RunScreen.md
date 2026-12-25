# Deployment_RunScreen

- **Address:** `0x1401F2C50`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Deployment_RunScreen(void *state)`
- **Callers:** Deployment_RunSteps
- **Callees:** Guide_TryAutoShow, SceneVar_Read, Deployment_StepState, Deployment_HandleInput, Deployment_ShowGuide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The frame of the live deployment screen.

## Behavior

- V: runs the placement steps, the buttons and the footer guide.

## State touched

- Calls: [Guide_TryAutoShow](Guide_TryAutoShow.md), [SceneVar_Read](SceneVar_Read.md), [Deployment_StepState](Deployment_StepState.md), [Deployment_HandleInput](Deployment_HandleInput.md), [Deployment_ShowGuide](Deployment_ShowGuide.md)

## Referenced by

- Called by: [Deployment_RunSteps](Deployment_RunSteps.md)

## Open questions

None recorded.
