# EffectSequence_AllocEntry

- **Address:** `0x1403109E8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned char EffectSequence_AllocEntry(void)`
- **Callers:** EffectSequence_Add, EffectSequence_AddProjectile, EffectSequence_AddWeaponHit, EffectSequence_ProjectileFlight
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes an entry off the effect sequence free list and puts it at the head of the active list; returns its index.

## Behavior

- V: the free list head is word_1437A62A4 and the active list head word_1437A62A0; entries are 96 bytes at 0x1437A5C40, linked by byte +0 (next) and byte +1 (previous).
- V: clears the word at +12 and the 32 bytes at +52..+83; the effect kind word at +4 and the other fields keep what the entry held before (the creators write them).
- V: with an empty free list it returns 0 and changes nothing (index 0 is the lists' end marker). There are 16 entries, 1 to 16 (PermanentVfx_InitTables).
- V (2026-12-26): none of its four callers tests for 0: with all 16 in use they fill entry 0, which is in neither list, and EffectSequence_Add leaves its state (+8) at 1. Nothing runs that entry or ends it (see EventDataLoad_Poll, which can wait on it).

## Referenced by

- Called by: [EffectSequence_Add](EffectSequence_Add.md), [EffectSequence_AddProjectile](EffectSequence_AddProjectile.md), [EffectSequence_AddWeaponHit](EffectSequence_AddWeaponHit.md), [EffectSequence_ProjectileFlight](EffectSequence_ProjectileFlight.md)

## Notes

Name is ours (was sub_1403109E8).

## Open questions

None recorded.
