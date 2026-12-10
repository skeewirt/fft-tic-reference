# SceneObjects_DrawAll

- **Address:** `0x14026DEF8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char SceneObjects_DrawAll(void)`
- **Callers:** not recorded
- **Callees:** SceneUnit_Draw, SceneUnit_DrawFrame, sub_140268880, sub_1402664C8, BattleAct_GetActorObject, sub_1400CB780

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Each frame, draws every battle unit of the scene object list.

## Behavior

- V: first, for every scene object with a slot of 1..383 and a flag byte of its own set, runs sub_140268880 (the flag is cleared in battle state 64).
- V: unless the renderer's flag (g_CharaRenderer +148128, byte +1096) is set: in most battle states it runs sub_1402664C8 for the visible units (not while any of four globals is non-zero, nor for 60 frames after), then rebuilds the body frame of the unit BattleAct_GetActorObject returns (SceneUnit_DrawFrame) and calls SceneUnit_Draw for every scene object.

## State touched

- Calls: [SceneUnit_Draw](SceneUnit_Draw.md), [SceneUnit_DrawFrame](SceneUnit_DrawFrame.md), [BattleAct_GetActorObject](BattleAct_GetActorObject.md)

## Notes

Read in IDA (2026-12-02); was sub_14026DEF8.

## Open questions

? who calls it (not read); ? what sub_1402664C8 and sub_140268880 draw (I: shadows and status marks).
