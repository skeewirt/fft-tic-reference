# BattleUI_SetZodiacPercent

- **Address:** `0x1400E52CC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleUI_SetZodiacPercent(void *self, int zodiac_class)`
- **Callers:** Battle_UnitStatusFillAlt, sub_1402DF374
- **Callees:** FormatArgs_Push, sub_14028F754

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the zodiac percent of a class (the figure beside the hit chance) into the battle panel text.

## Behavior

- V: the percent is the dword table 0x140723720 (100, 75, 125, 100) for classes 0..3, 50 for 4 and 150 for 5 (immediates), 100 otherwise: the same values Formula_Zodiac applies.
- V: it appends the number as a format argument (FormatArgs_Push) to the text at +0x6AE8 of the panel object and refreshes it (sub_14028F754 on +0x6AA8); nothing when the panel object (manager +0x10 -> +0x40 -> +0x40) is absent.

## State touched

- Calls: [FormatArgs_Push](FormatArgs_Push.md)

## Referenced by

- Called by: [Battle_UnitStatusFillAlt](Battle_UnitStatusFillAlt.md), [sub_1402DF374](sub_1402DF374.md)

## Notes

Read in IDA (2026-11-30); was sub_1400E52CC.

## Open questions

None recorded.
