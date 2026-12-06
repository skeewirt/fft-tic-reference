# ArithmeticksSkillsets

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x140684E44`
- **Rows:** 4 rows of 1 byte
- **Keyed by:** draw & 3 (sub_14038BF34) or the walk index 0..3 (sub_140388EB4)
- **Read by:** [sub_14038BF34](../functions/sub_14038BF34.md), [sub_140388EB4](../functions/sub_140388EB4.md), [ClassicMenu_LoadPageArtPack](../functions/ClassicMenu_LoadPageArtPack.md)
- **Row layout:** [ArithmeticksSkillsetsRow](../structs/ArithmeticksSkillsetsRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The four skillsets whose spells the AI casts through Arithmeticks: 10 White Magicks, 11 Black Magicks, 12 Time Magicks, 16 Mystic Arts. The player's list of castable spells (Unit_ListArithmeticksSpells) holds the same four bytes as an immediate of its own, so the rule exists twice. The same 0x4C-byte object continues with two 7-entry dword tables (run starts 0, 6 ... 36 and 0, 60 ... 360) that ClassicMenu_LoadPageArtPack reads. Verdict: designer-data.

## Behavior

- V: sub_14038BF34 (the AI's random Arithmeticks action) takes the byte at draw & 3 and builds that skillset's list with Skillset_BuildAbilityList(set, 1); sub_140388EB4 (the AI's Arithmeticks search) walks the four bytes in order.
- V: Unit_ListArithmeticksSpells stores the immediate 0x100C0B0A (the same bytes 0A 0B 0C 10) and walks it the same way for the battle menu.
- V: ClassicMenu_LoadPageArtPack (0x140343770) reads the two dword tables that follow in the same 0x4C-byte object.

## Notes

Our names. Tags: V layout, V meaning. An earlier version of this page read the four bytes as the tabs of a legacy ability menu: the readers are the AI's Arithmeticks code.

## Open questions

- ?: what unit the run starts of the two dword tables count (sprite cells or tiles of the page art)
