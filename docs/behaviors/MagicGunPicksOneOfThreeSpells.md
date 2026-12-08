# MagicGunPicksOneOfThreeSpells

- **Kind:** observed behaviour
- **Scope:** engine (formula 4, magic guns)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Formula_04_MagicGun](../functions/Formula_04_MagicGun.md), [Battle_Rand15](../functions/Battle_Rand15.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A magic gun rolls 0..99: below 10 it casts the strongest of its element's three spells, below 40 the middle one, else the weakest.

## Behavior

- V: Formula_04_MagicGun: roll = Battle_Rand15 x 100 >> 15; the weapon's element byte (byte_1407B07AE) picks one of three branches (bit 0x80, bit 0x40, else), each comparing the roll with 10 and 40 (cmp al, 0Ah / 28h at 0x140307207 / 0x140307210, 0x140307228 / 0x140307233, 0x140307243 / 0x140307253) and choosing ability 0x12 / 0x11 / 0x10, 0x16 / 0x15 / 0x14 or 0x1A / 0x19 / 0x18.

## Open questions

None recorded.
