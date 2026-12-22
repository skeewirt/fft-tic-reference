# Formula_14_DeathInstantKill

- **Address:** `0x140307640`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_14(void)`
- **Callers:** Formula dispatcher (`Formula_106_ReDispatchChainFormula`)
- **Callees:** shared formula pipeline (see [Battle formulas](../areas/formulas.md))
- **Dispatch ID:** 14

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Instant death: a magic hit check followed by percentage-of-max-HP damage, with undead and immunity handling.

## Behavior

- V: Current-build decompilation confirms the chain and arithmetic shown above.
- V: Current-build symbol size is 262 bytes.
- V: Typical abilities: Death.
- V: a target that is Undead (+0x61 bit 0x10) skips the evade gate and the target's own modifiers. Past the roll and Formula_RevivePrecheck its result becomes a heal (R+8, kind byte 0x40), and the first byte of the pending statuses (R+29: ids 0..7, KO among them) is cleared, so the KO the inflict row set does not land.
- V: a living target that is immune to KO (+0x5C bit 0x20) gets no effect (hit 0, reason 7, hit percent 0); any other gets the damage with the kind byte 0x80 alone, so the pending KO is applied but not marked as a status change.
- V: the byte 0x1407B0789 is this formula's own note that the target is Undead; nothing else uses it.

## Calculation

```text
Hit = (MA_modified + X_with_zodiac)
 where MA = MA × [×5/4 element] × [×4/3 MagicAttackUp]
 + [×2/3 Shell] × [×3/2 Chicken or Toad] (if not Undead bypass)
 × Zodiac × Faith(caster×target/10000)
On hit: Damage = (Y × MaxHP + 99) / 100
Undead → heals instead | Immune → miss | Reflect → bounced
```

## Notes

Address and size are current-build values from `symbols/functions.json`. The calculation was verified by decompiling the current function; the earlier formula research was used only as a starting point.

## Open questions

None recorded.
