# MapModel_TakeGroupBit

- **Address:** `0x14027A494`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *MapModel_TakeGroupBit(void *list, int group)`
- **Callers:** MapGroup_MarkFaceCorners
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the entry of group in a corner list, with its bit 1 << group cleared from every corner of the list; 0 when the list has fewer entries.

## Behavior

- V: the entries are 16 bytes from the pointer at list +72, as many as list +4: the bit word at +0 (set to 1 << group here) and the list at +8.
- V: the list's corner flag words (2 bytes each, from the pointer at +16, as many as list +0) all lose the bit.

## Open questions

None recorded.
