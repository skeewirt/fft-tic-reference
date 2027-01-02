# BattleAct_GetActorObject

- **Address:** `0x14026079C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `SceneObject *BattleAct_GetActorObject(void)`
- **Callers:** 51 call sites, among them BattleAct_EndStep (0x140205A89)
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the scene object of the unit whose action is in play: walks g_SceneObjectList (next pointer at +0) for the object whose byte +8 equals dword_140C6AD8C; null when none.

## Behavior

- V: the returned object's +0x148 is its battle unit record (the unit's ability word at +0x1A2), +0x1A9 the action's target count and +0x1AA the targets' unit numbers (BattleAct_EndStep reads them).
- V (seen live 2026-12-09): during Ramza's self-cast the actor object's target list held his own unit number (16).

## Referenced by

- Called by: [BattleAct_EndStep](BattleAct_EndStep.md), [BattleTurn_ReturnToMenu](BattleTurn_ReturnToMenu.md), [EffectScript_StartTimelinePhase](EffectScript_StartTimelinePhase.md), [SceneObjects_DrawAll](SceneObjects_DrawAll.md), [TurnPanel_RefreshUnit](TurnPanel_RefreshUnit.md), [sub_14020A7F0](sub_14020A7F0.md)

## Notes

The name is ours (IDB: sub_14026079C).

## Open questions

None recorded.
