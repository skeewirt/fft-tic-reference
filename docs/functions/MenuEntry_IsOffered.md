# MenuEntry_IsOffered

- **Address:** `0x140162D38`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char MenuEntry_IsOffered(void *menu, int entry)`
- **Callers:** sub_140162C68, sub_140163EA0
- **Callees:** SceneVar_Read, NxdRegistry_Find, ZodiacStone_AnyMet, Collection_AnyObtained, sub_140165FCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether an entry of the Chronicle menu is offered (1) or not (0).

## Behavior

- V: entries 0 and 1 always; 2 when one of the first 64 words of a list in the UI manager (+6666) is set together with a byte beside it; 3 ZodiacStone_AnyMet; 4 when sub_140165FCC accepts a row of nxd table 148; 5 Collection_AnyObtained; 7, 8 and 9 always; any other number 0.
- V: entry 6 (the errands): the loop runs i from 0 below the row count of nxd table 182 (Profit) and answers 1 at the first i whose event variable 864 + i has bit 0x04 (completed).
- V (seen live): the loop's end is the number of rows, not the highest id. With more than 160 rows and no errand completed it reads event variable 1024, one past the last; SceneVar_ResolveSlot answers null there and SceneVar_Alu faults at 0x1402427A8 when the main menu opens.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [NxdRegistry_Find](NxdRegistry_Find.md), [ZodiacStone_AnyMet](ZodiacStone_AnyMet.md), [Collection_AnyObtained](Collection_AnyObtained.md)

## Notes

Name is ours.

## Open questions

None recorded.
