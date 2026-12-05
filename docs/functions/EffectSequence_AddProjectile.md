# EffectSequence_AddProjectile

- **Address:** `0x140310C24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned char EffectSequence_AddProjectile(unsigned int kind_and_selector, const unsigned short *source)`
- **Callers:** BattleAnim_PickProjectile (effect kind 6 when its word +322 is 148, 16 when it is 382 or 368..393, else from the byte table at 0x140673678 by its byte +338)
- **Callees:** EffectSequence_AllocEntry

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues the effect sequence entry of a thrown or shot projectile: as EffectSequence_Add, with the effect kind and the selector packed in one argument.

## Behavior

- V: the effect kind is the low word of the first argument and the selector its high word; the kind byte (+3) comes from tbl_EffectKindRecords as in EffectSequence_Add.
- V: writes +4 = the effect kind, +6 = the selector word, +8 = state 1, +12 = 0, +16 / +24 = 12 bytes from the source record's +196, +28 / +36 = 12 bytes from its +4, +40 = its word +232, and +44 = the source's first word; returns the entry index.

## State touched

- Calls: [EffectSequence_AllocEntry](EffectSequence_AllocEntry.md)

## Referenced by

- Called by: [BattleAnim_PickProjectile](BattleAnim_PickProjectile.md)

## Notes

Name is ours (was sub_140310C24).

## Open questions

None recorded.
