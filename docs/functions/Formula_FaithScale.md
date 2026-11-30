# Formula_FaithScale

- **Address:** `0x140306258`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_FaithScale(void)`
- **Callers:** Formula_08_BlackMagickSummonDamage, Formula_11_FaithBasedBuff, Formula_12_MagicalHealing, Formula_13_RaiseRevive, Formula_14_DeathInstantKill, Formula_18_Quick, and 4 more (IDA code references)
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Scales R+6 by the caster's and the target's faith: R+6 = R+6 * casterFaith * targetFaith / 10000.

## Behavior

- V: for the caster (+0x65) bit 0x80 (Faith) sets the faith byte g_FormulaBlock +5 to 100 and bit 0x40 (Atheist) sets it to 0; for the target the same two bits decide g_FormulaBlock +4; otherwise the bytes keep the values Battle_ResolveAction stored.
- V: then R+6 = R+6 * (+5 byte) * (+4 byte) / 10000.
- V: the stored bytes are the units' Faith (+0x2D): Battle_ResolveAction copies the caster's to g_FormulaBlock +5 and the target's to +4 before the formula runs; the formulas that scale damage or a chance by faith call this block (10 callers).
- V: the bytes keep the values set here (100 or 0), so a later reader in the same action sees them as the faith in use; the test is the same either way.
- V: R+6 * caster * target is computed in 32 bits from the signed word and divided by 10000 truncating toward zero (imul 0x68DB8BAD, sar 12, plus the sign bit); the word keeps the low 16 bits.
- V (code scan 2026-11-29, every read of status byte +0x65): Faith and Atheist are tested only here, in Formula_20_GolemShield and in Formula_31_IaidoNether, each with its own copy of the test (sign of the byte for Faith, bit 0x40 for Atheist, Atheist last).

## Referenced by

- Called by: [Formula_04_MagicGun](Formula_04_MagicGun.md), [Formula_MagicHitElem](Formula_MagicHitElem.md), [Formula_MagicHitNoElem](Formula_MagicHitNoElem.md)

## Notes

152 bytes, read whole. Crosscheck: the bit 0x80 tests are sign tests of the status byte (bit 7), so no 0x80 immediate appears; +0x2D (the unit Faith) is read by Battle_ResolveAction, not here.

## Open questions

None recorded.
