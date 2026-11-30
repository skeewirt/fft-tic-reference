# PoisonAndRegenTakeAnEighth

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_TurnEngine](../functions/Battle_TurnEngine.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

At the end of a unit's turn Poison deals max HP / 8 and Regen heals max HP / 8 (shifts right by 3; Poison first, then only one of them).

## Behavior

- V (code read): phase 19, shr ax, 3 at 0x14030F60E (damage word +6, kind 0x80) and 0x14030F624 (heal word +8, kind 0x40); no other code takes max HP >> 3.

## Open questions

None recorded.
