# EffectSequence_Add

- **Address:** `0x140310B64`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned char EffectSequence_Add(unsigned short effect_kind, short selector, const void *source)`
- **Callers:** Effect_SelectForAbility (three calls: a kind from the byte table at 0x140682B98, and the constants 17 and 18), EffectScript_OpRunTimeline (kind 10), EffectSequence_AddForSceneUnit
- **Callees:** EffectSequence_AllocEntry

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues one effect sequence entry of an effect kind: the kind byte comes from the effect kind's row of tbl_EffectKindRecords.

## Behavior

- V: takes an entry (EffectSequence_AllocEntry) and writes its kind byte (+3) from byte 0 of tbl_EffectKindRecords (0x140682FF0, 4 bytes per effect kind); the effect kind is not bounded (22 rows).
- V: writes +4 = the effect kind, +6 = the selector word, +8 = state 1, +12 = 0, +16 / +24 = 12 bytes from the source record's +196, +28 / +36 = 12 bytes from its +4, +40 = its word +232; returns the entry index.

## State touched

- Calls: [EffectSequence_AllocEntry](EffectSequence_AllocEntry.md)

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md), [EffectSequence_AddForSceneUnit](EffectSequence_AddForSceneUnit.md), [Effect_SelectForAbility](Effect_SelectForAbility.md)

## Notes

Name is ours (was sub_140310B64).

## Open questions

? how the byte table at 0x140682B98 is indexed (by the low word of Effect_SelectForAbility's first argument) and how long it is.
