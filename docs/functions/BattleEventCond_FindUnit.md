# BattleEventCond_FindUnit

- **Address:** `0x140239144`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int BattleEventCond_FindUnit(int key)`
- **Callers:** BattleEventCond_Eval
- **Callees:** ScenePreview_FindEntry, Unit_FindByCharacter

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the battle unit record a battle condition names: by event unit number first, by character number second.

## Behavior

- V: ScenePreview_FindEntry(key) (a unit whose +401 == key) gives its g_PreviewUnitTable record.
- V: when there is none and key is 1..73: Unit_FindByCharacter(key) (a unit whose byte +0 == key), taken only when that unit's +401 is 120..124; otherwise -1.

## State touched

- Calls: [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [Unit_FindByCharacter](Unit_FindByCharacter.md)

## Referenced by

- Called by: [BattleEventCond_Eval](BattleEventCond_Eval.md)

## Open questions

None recorded.
