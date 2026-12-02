# AnAbilityKeepsTheWeaponOnlyWithItsFlagBits

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_ResolveAction](../functions/Battle_ResolveAction.md), [Formula_WeaponAB](../functions/Formula_WeaponAB.md), [Formula_PhysMods](../functions/Formula_PhysMods.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

For an ability (id below 368, command kinds 0 / 3 / 6), Battle_ResolveAction sets the formula frame's weapon word (g_FormulaBlock +0xA) to the user's weapon and then clears it to 0 unless byte 3 of the ability's action record (the copy at 0x1407B0797) has bit 0x04 or 0x20 (ids 357 and kind 7 excepted). Formula_WeaponAB then takes the bare-hands path: A = PA, B = PA x Brave / 100 (at least 1).

## Behavior

- V (code read): `if ((record[3] & 0x24) == 0 && kind != 7 && id != 357) g_FormulaBlock.weapon = 0` after the action record is copied; the weapon record copy (WP at 0x1407B07AC) was made before, from the user's weapon.
- V (code read): Formula_WeaponAB reads the item word: 0 gives A = PA, B = PA x Brave / 100 (1 when that is 0); a sword (category 3) gives A = PA, B = WP; category 4 A = PA x Brave / 100, B = WP.
- V (stock data): bit 0x20 is in the rows of the Knight's Rend skills (formulas 37, 43) and the Attack-like rows of formula 13 / 63 / 64 / 106; bit 0x04 in the Holy Sword family (45..48) and others with their own range (4, 12 or 5 as the whole byte).
- V (seen live 2026-12-01, a tested limit): a sword strike whose row byte 3 was 0x09 dealt 17 where Attack dealt 26 on the same target, and 6 when the user's Brave was 10 (the bare-hands B); with 0x0D (0x04 added) the same strike's preview followed the weapon (A x B = 28 for both).

## Open questions

None recorded.
