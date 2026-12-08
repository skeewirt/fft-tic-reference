# Battle_FallDamage

- **Address:** `0x140309540`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Battle_FallDamage(void)`
- **Callers:** Battle_ResolveAction
- **Callees:** Battle_ResultReset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The damage a knocked-back unit takes from the fall: (fall / 2 - Jump) x max HP / 10, at most 999.

## Behavior

- V: resets the action block and the caster result (Battle_ResultReset twice), clears bit 0x80 of the knockback kind byte 0x1407B0790 and sets the block byte +39 to 1.
- V: nothing more when the unit (g_BattleActingUnit) has Crystal or KO (+0x61 & 0x60) or Stone (+0x62 bit 0x80).
- V: only when the knockback kind (0x1407B0790, now without bit 0x80) is 1, i.e. Formula_KnockbackCalc stored 0x81: the fall in half-steps (0x1407B0791, written by Knockback_PickLandingLayer) halved, minus the unit's Jump (+0x43); when that is above 0 the damage = it x max HP (+0x32) / 10 (signed division), capped at 999 (mov eax, 3E7h at 0x1403095C6).
- V: block word +6 = the damage (0 otherwise); a non-zero damage sets block byte +39 to 0x81.

## Referenced by

- Observed behaviours: [FallDamagePerStepOverJump](../behaviors/FallDamagePerStepOverJump.md)

## Notes

Read whole in IDA (2026-11-30). So a knockback of kind 0x82 (Formula_KnockbackCalc: sub_140283AB8 negative and the target's +0x63 bits 0x06 clear) deals no fall damage, and a fall within twice the unit's Jump deals none either. Crosscheck: the Stone test (bit 0x80) is a sign test of the byte and the bit is cleared with and 7Fh, so no 0x80 immediate exists.

## Open questions

None recorded.
