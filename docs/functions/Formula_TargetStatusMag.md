# Formula_TargetStatusMag

- **Address:** `0x140305E64`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_TargetStatusMag(void)`
- **Callers:** Formula_08_BlackMagickSummonDamage, Formula_14_DeathInstantKill, Formula_26_StatSap, Formula_31_IaidoNether, Formula_33_DrawOutDamageStatus, Formula_MagicDamageTail, and 4 more (IDA code references)
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The target's status modifiers against a magic hit.

## Behavior

- V: target +0x64 bit 0x10 (status 27, Shell): A = A * 2 / 3.
- V: target +0x63 bits 0x06 (Chicken, Toad): A = A * 3 / 2, once for the pair.
- V: the arithmetic is signed and truncates toward zero: x2/3 is computed on 2 * A in 32 bits (imul by 0x55555556 plus the sign bit), x3/2 as (3 * A + (1 when negative)) >> 1; each step starts from the 16-bit word the step before stored, so a large A wraps there.

## Referenced by

- Called by: [Formula_04_MagicGun](Formula_04_MagicGun.md), [Formula_MagicDamageTail](Formula_MagicDamageTail.md), [Formula_MagicHitElem](Formula_MagicHitElem.md), [Formula_MagicHitNoElem](Formula_MagicHitNoElem.md), [Formula_MagicHitNoFaith](Formula_MagicHitNoFaith.md)
- Observed behaviours: [BattleStatChangeAndCtGainSteps](../behaviors/BattleStatChangeAndCtGainSteps.md)

## Notes

Source: block B23 (2026-11-12). 79 bytes, read whole. Unlike the physical twin it has no Sleep / Readying step. It is a leaf function (no unwind entry).

## Open questions

None recorded.
