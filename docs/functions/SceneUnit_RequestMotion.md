# SceneUnit_RequestMotion

- **Address:** `0x140272A04`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_RequestMotion(int16_t slot, int value)`
- **Callers:** Deployment_Start, sub_14021F414, EffectScript_StartTimelinePhase, EffectScript_StartTargetPhase
- **Callees:** SceneObject_FindBySlot, EventSprite_ApplyPalette, sub_14026947C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Asks a unit's sprite to start a motion: stores value + 1 in the scene object's request word, which SceneUnit_UpdateMotion turns into a sequence on the next frame. Event and battle effect code both call it.

## Behavior

- V: finds the unit's scene object with SceneObject_FindBySlot and does nothing without one.
- V: stores value + 1 in the object's word +0x10 (the motion request).
- V: in event 439 (g_LoadedEventNumber) for a unit whose sprite byte (+0xA) is 0x45: value 600 first calls EventSprite_ApplyPalette(slot, 1, 2); value 2 calls sub_14026947C(object, 0, 1) and zeroes the dword at 0x142E7FB18 + 4 x (n + 420) when that dword is 100 or more.
- I: n is the unit's slot (the register the decompiler shows is the one SceneObject_FindBySlot was given).
- V (code read, SceneUnit_UpdateMotion): a request r becomes sequence 2 r (front view) or 2 r + 1 (back view), the view word coming from tbl_SpriteDir4ViewBase.
- V (code read, SceneUnit_StepSequence): sequences below 500 are read from the unit's own sequence table; 500..563 from the 64 sequences of extra page 0 (+0x18) and 600..663 from those of extra page 1. So requests 250..281 and 300..331 play event sprite sequences.
- V (seen live 2026-12-06): with a block on page 1, request 312 (written directly as the request word) drew a battle unit in frame 24 of that block.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [EventSprite_ApplyPalette](EventSprite_ApplyPalette.md)

## Referenced by

- Called by: [Deployment_Start](Deployment_Start.md)
- Observed behaviours: [EventSpritesDrawOnAnyUnit](../behaviors/EventSpritesDrawOnAnyUnit.md), [GenericSheetsHaveFewUnusedPoses](../behaviors/GenericSheetsHaveFewUnusedPoses.md)

## Notes

Read whole in IDA (2026-12-06); was sub_140272A04. Event 439 is a story event of the Eagrose Castle keep battle (data/names battles: events 436, 439, 440), which loads block 89 on page 1. The effect script callers make it reachable from an ability's effect.

## Open questions

? what the dword at 0x142E7FB18 + 4 x (n + 420) counts and what sub_14026947C does with it.
