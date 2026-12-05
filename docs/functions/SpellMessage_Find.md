# SpellMessage_Find

- **Address:** `0x1400F89C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SpellMessage_Find(int pattern, int ability)`
- **Callers:** sub_140233588
- **Callees:** NxdTable_GetEntryCount, NxdTable_GetEntryByKeys2, NxdRegistry_Find, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the SpellMessage row of a voice pattern for an ability.

## Behavior

- V: walks the SpellMessage (table 146) set named by the pattern by index; returns the first row whose +0x4 equals the ability id.

## State touched

- Calls: [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_SpellMessageTable](../globals/g_SpellMessageTable.md)

## Referenced by

- Appears in flows: [SpokenAbilityLine](../flows/SpokenAbilityLine.md)
- Observed behaviours: [SpellLineByVoicePattern](../behaviors/SpellLineByVoicePattern.md)

## Open questions

None recorded.
