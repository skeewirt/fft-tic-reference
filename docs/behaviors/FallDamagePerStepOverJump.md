# FallDamagePerStepOverJump

- **Kind:** observed behaviour
- **Scope:** engine (a unit dropping from a height)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_FallDamage](../functions/Battle_FallDamage.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit that drops more steps than its Jump takes max HP x (the steps beyond Jump) / 10.

## Behavior

- V: Battle_FallDamage, when the formula block's +0x20 byte (g_FormulaBlock 0x1407B0770) is 1: steps = its +0x21 byte (half-steps) / 2 - Jump (+0x43); for steps above 0 the damage = max HP x steps / 10 (imul by 0x66666667, sar 2; 0x1403095AD..0x1403095C3).
- V: nothing is dealt to a unit with +0x61 & 0x60 (Crystal or KO) or whose +0x62 is below dl (signed). I: dl is 0 there, so the test is Stone (+0x62 bit 0x80).

## Open questions

? which move kinds fill the drop byte +0x21.
