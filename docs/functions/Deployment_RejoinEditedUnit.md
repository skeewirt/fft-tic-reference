# Deployment_RejoinEditedUnit

- **Address:** `0x1401F0948`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Deployment_RejoinEditedUnit(void *state, ...)`
- **Callers:** sub_14020F660
- **Callees:** Deployment_FillCarouselCards, SceneObject_FindBySlot, SceneUnit_Release, SceneTask_WaitFrame, Battle_JoinUnitAndLoad, Battle_RebuildUnitTable

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After a Status page opened from the deployment screen, frees the unit and joins it again on its tile, so new gear and jobs show.

## Behavior

- V: it then rebuilds the records of the placed units.

## State touched

- Calls: [Deployment_FillCarouselCards](Deployment_FillCarouselCards.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [SceneUnit_Release](SceneUnit_Release.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [Battle_JoinUnitAndLoad](Battle_JoinUnitAndLoad.md), [Battle_RebuildUnitTable](Battle_RebuildUnitTable.md)

## Open questions

None recorded.
