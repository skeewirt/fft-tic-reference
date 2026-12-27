# Deployment_ShowGuide

- **Address:** `0x1401F5808`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `double Deployment_ShowGuide(void *state)`
- **Callers:** Deployment_RunScreen, sub_140209218, sub_14020A744
- **Callees:** SceneVar_Read, Deployment_LoadAreaPlacement, Deployment_ReadyToCommence, UIGuide_Show

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the footer row of the deployment screen.

## Behavior

- V: rows 2187 (one area) and 2178 / 2182 (two areas) are used for the leader when he cannot be removed.
- V: the choice between 2182 and 2183 tests party record 0 without testing event variable 511.
- V: the chosen row is handed to UIGuide_SetRow at 0x1401F5AD3.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [Deployment_LoadAreaPlacement](Deployment_LoadAreaPlacement.md), [Deployment_ReadyToCommence](Deployment_ReadyToCommence.md), [UIGuide_Show](UIGuide_Show.md)

## Referenced by

- Called by: [Deployment_RunScreen](Deployment_RunScreen.md)

## Open questions

None recorded.
