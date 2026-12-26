# g_SceneObjectList

- **Kind:** global
- **Address:** `0x140D3A410`
- **Type:** `SceneObject *`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Head of the scene object list (next pointer at +0). Walked by SceneObject_FindByUnitIndex; rebuilt from the in-use flags when a battle capture is restored.

## Referenced by

- Observed behaviours: [DrawnUnitsAreFoundByWalkingOneList](../behaviors/DrawnUnitsAreFoundByWalkingOneList.md)
- Read by: [Battle_FindUnitNodeAt](../functions/Battle_FindUnitNodeAt.md), [SceneUnit_MountAtMoveEnd](../functions/SceneUnit_MountAtMoveEnd.md)

## Open questions

None recorded.
