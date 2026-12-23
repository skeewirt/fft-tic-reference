# EffectSequence_AddWeaponHit

- **Address:** `0x1401FAC00`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectSequence_AddWeaponHit(void *scene_unit)`
- **Callers:** sub_1401FAEE8 (the strike's impact: weapon sound, reaction voice, result label, then this), SceneUnit_StepSequence
- **Callees:** Item_GetWeaponRecord, sub_1401FAAC8, EffectSequence_AllocEntry

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues the hit effect of a weapon strike on its target: effect kind 7, 18 or 20 by the strike's record, tinted by the weapon's element.

## Behavior

- V: fills the strike's 234-byte record (sub_1401FAAC8; a word at +232 ends it) and returns if its first word is 0; the weapon (Item_GetWeaponRecord of the unit's word +336) gives the element byte +6, matched against ElementMaskOrder: the first matching position is the selector (+6), 0 for a weapon with no element.
- V: the record's byte +9 picks the effect kind: 0, 1, 3, 4 = 7; 5 = 20; 6, 7 = 18; any other value keeps the word +4 the entry held before (EffectSequence_AllocEntry does not clear it).
- V: the kind byte (+3) comes from tbl_EffectKindRecords by that effect kind; state 1.
- V (seen live 2026-12-05, Mandalia Plain random battle): a sword strike of the party and an enemy's strike each queued one entry of effect kind 7, which ran about 33 calls of EffectSequence_Run before its handler returned 0.

## State touched

- Calls: [Item_GetWeaponRecord](Item_GetWeaponRecord.md), [EffectSequence_AllocEntry](EffectSequence_AllocEntry.md)

## Referenced by

- Called by: [SceneUnit_LandWeaponStrike](SceneUnit_LandWeaponStrike.md)
- Observed behaviours: [EffectSpritesTakeElementPalettes](../behaviors/EffectSpritesTakeElementPalettes.md)

## Notes

Name is ours (was sub_1401FAC00).

## Open questions

? what the record's byte +9 is (I: a weapon or strike class).
