# EffectSpritesTakeElementPalettes

- **Kind:** observed behaviour
- **Scope:** engine (battle effect sprites: hit sparks, bursts, rings)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EffectSequence_HitFlashSprites](../functions/EffectSequence_HitFlashSprites.md), [EffectSequence_AddWeaponHit](../functions/EffectSequence_AddWeaponHit.md), [EffectSprites_Spawn](../functions/EffectSprites_Spawn.md), [EffectObject_Step](../functions/EffectObject_Step.md), [EffectObject_BuildFrameQuad](../functions/EffectObject_BuildFrameQuad.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle's small effect sprites are frames of the effect page (video memory x 512; the burst picture of fftpack/unit/battle_wep_spr.bin fills rows 112..255) drawn additively in a palette of bank 11 (the file's +66560 block); a weapon hit's spark takes the palette of the weapon's element.

## Behavior

- V: a spawn group row of exe.battle.effect_sprite_spawn names a frame script (byte +0) in tbl_EffectObjectFrameScripts (0x1407B07C0: a word offset per script, then a word count and (frame << 8 | wait) words); EffectObject_Step plays it and EffectObject_BuildFrameQuad draws the frame's rectangle of exe.effect.object_frames (a negative width or height mirrors it).
- V (data): 95 of the 107 frames carry draw bits 1 (added to the scene), 10 carry 3; the hit spark's frames 0..4 cut the 32 x 32 picture at (8, 120) of the page, its second set frame 22 the 8 x 8 one at (128, 120).
- V: EffectSequence_HitFlashSprites spawns group 0 with palette word 0x7AC0 + the entry's selector and group 1 (group 9 for sub-kind 3) with 0x7ACA; 0x7AC0 is video memory y 491, palette bank 11.
- V: EffectSequence_AddWeaponHit sets the selector to the weapon's element slot in ElementMaskOrder (0 no element, 1 Fire, 2 Water, 3 Earth, 4 Wind, 5 Holy, 6 Dark, 7 Ice, 8 Lightning); bank 11's palettes 1..8 are red, blue, brown, green, pale, purple, blue and yellow ramps.
- V: EffectSprites_Spawn stores 31424 + its second argument; its callers pass groups 13 / 11 / 9 / 12 / 11 / 11 / 10 for groups 16 / 10 / 6 / 8 / 5 / 15 / 11 and 9 + a run-time value for group 7; EffectSequence_SpawnGroup4PerUnit writes 0x7ACF and EffectSequence_SpawnGroup14Ring 0x7ACC.
- I (seen live 2026-12-09): a sword with no element drew a lavender-blue glow on the target it hit, as palette 0 added to the scene would.

## Notes

Our name.

## Open questions

? which effects use groups 2, 3, 12 and 13 and with which palettes.
