# DrawnUnitsAreFoundByWalkingOneList

- **Kind:** observed behaviour
- **Scope:** engine (battle scene objects)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [g_SceneObjectList](../globals/g_SceneObjectList.md), [SceneObject_FindByUnitIndex](../functions/SceneObject_FindByUnitIndex.md), [SceneObject_FindBySlot](../functions/SceneObject_FindBySlot.md), [ScenePreview_SlotOfIndex](../functions/ScenePreview_SlotOfIndex.md), [BattleFormation_DrawUnits](../functions/BattleFormation_DrawUnits.md), [TurnPanel_SetUnitPanel](../functions/TurnPanel_SetUnitPanel.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

All drawn units are one linked list with no index beside it. Whoever wants the object of a unit or of a drawing slot walks it from its head, so asking for every unit costs the square of their number.

## Behavior

- V: SceneObject_FindBySlot compares the object's slot byte (207 places call it), SceneObject_FindByUnitIndex and ScenePreview_SlotOfIndex the number in the unit's record (63 and 14 places).
- V: on every frame of a battle BattleFormation_DrawUnits asks twice for each of the 21 units, once to put them in order by depth and once to place their tags. TurnPanel_SetUnitPanel asks once for each unit whose tag is filled again.

## Open questions

None recorded.
