# AnInterfaceNameCountsItsHoldersInSixteenBits

- **Kind:** observed behaviour
- **Scope:** engine (interface names)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [UIName_Intern](../functions/UIName_Intern.md), [UIName_Assign](../functions/UIName_Assign.md), [UIName_ReleaseKey](../functions/UIName_ReleaseKey.md), [g_UINameTable](../globals/g_UINameTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The interface keeps each name once and counts who holds it in a signed 16-bit word. Past 32,767 holders the count is negative, and the next new name of the same list is written over it.

## Behavior

- V: an entry has 16 bytes: +0 the text, +8 its hash, +12 the holders (signed word), +14 1 when the text is the table's to free.
- V: a holder is added at 0x1403D87AF (a name copied), 0x1403D8840 (a name given to another holder) and 0x1403D8B73 (a name looked up), and taken off at 0x1403D8D63. None of them tests the count before.
- V: UIName_Intern takes an entry with a count of 0 or less for free; UIName_ReleaseKey clears it, and frees its text when it is the table's.
- V: so past 32,767 holders a new name of the list can take the entry, and both have one number from then on; and with 32,769 or more the next holder to let go clears the name under all the others.

## Open questions

? the game's own screens come nowhere near the number; the largest count was not measured.
