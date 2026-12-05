# EffectSequence_AddForSceneUnit

- **Address:** `0x1401FAE5C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned char EffectSequence_AddForSceneUnit(void *scene_unit, unsigned int effect_kind)`
- **Callers:** Battle_ShowUnitLevelUp, Battle_ShowJobLevelUp, SceneUnit_CallbackSend19, sub_1401FCF10, sub_14020435C, sub_140269DC4, sub_140318090
- **Callees:** EffectSequence_Add

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues an effect sequence entry of an effect kind on a scene unit (EffectSequence_Add with the unit's slot and a selector from its record).

## Behavior

- V: does nothing when the scene unit's pointer at +328 is 0; otherwise the selector is byte +4 of that record and the source record carries the unit's slot (byte +8).
- V: effect kinds its callers pass: 13 (Battle_ShowUnitLevelUp, Battle_ShowJobLevelUp), 9, 11, 19 (SceneUnit_CallbackSend19), and computed ones.

## State touched

- Calls: [EffectSequence_Add](EffectSequence_Add.md)

## Notes

Name is ours (was sub_1401FAE5C).

## Open questions

None recorded.
