# Formula_66_ConstructPhysical

- **Address:** `0x140308B7C`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_66(void)`
- **Callers:** Formula dispatcher (`Formula_106_ReDispatchChainFormula`)
- **Callees:** shared formula pipeline (see [Battle formulas](../areas/formulas.md))
- **Dispatch ID:** 66

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Construct physical: the target takes PA x Y (after the zodiac step) and the user takes that amount / X.

## Behavior

- V (2026-12-20, decompile): R+6 = A x B, R+39 = 0x80; the caster result block RC+6 = (A x B) / X (signed 32-bit division of the 16-bit product by the record X byte, idiv at 0x140308BCD), RC+0 = 1, RC+39 = 0x80, whatever the quotient. An earlier reading of this sheet called the second amount a second hit on the target: it is the user's recoil.
- V (2026-12-20, mapped-exe test): with X = 0 the idiv raises an integer divide fault (0xC0000094 at 0x140308BCD), so an action row with formula 66 and X = 0 crashes the game; the four stock rows that use it (abilities 351..354) have X 8, 6, 4 and 4 (data/tables/exe_ability_action.jsonl).
- V: Current-build decompilation confirms the chain and arithmetic shown above.
- V: Current-build symbol size is 111 bytes.
- V: Typical abilities: Destroy, Compress, Dispose, Pulverize.

## Calculation

```text
A = PA, B = Y; Formula_Zodiac
Target: Damage = A x B (16 bits, not capped here)
User: Damage = A x B / X (the caster result block, marked as HP damage even when 0)
X = 0: the division faults (the game crashes)
```

## Notes

Address and size are current-build values from `symbols/functions.json`. The calculation was verified by decompiling the current function; the earlier formula research was used only as a starting point.

## Open questions

None recorded.
