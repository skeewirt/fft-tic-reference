# PseudoEffectWordBits

- **Kind:** observed behaviour
- **Scope:** engine (pseudo effect numbers, 37 x u16)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Effect_SelectForAbility](../functions/Effect_SelectForAbility.md), [g_EffectNumberPseudo](../globals/g_EffectNumberPseudo.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What the reader does with the bits of the 16-bit pseudo effect words (the effects an event script may start by number 512..548).

## Behavior

- V: the word is stored as read; bit 15 makes it negative and then the effect start is skipped (nothing starts, the stored number stays negative).
- V: otherwise the number is masked with 0x1FF (9 bits): bits 9..14 are removed and have no effect.
- V: the index is word - 512 when that is below 37, else 0.

## Open questions

None recorded.
