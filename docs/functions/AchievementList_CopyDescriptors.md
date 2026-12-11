# AchievementList_CopyDescriptors

- **Address:** `0x14017AE78`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int64_t AchievementList_CopyDescriptors(void *addon)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the achievement list: copies the manager's descriptor array into the list screen object.

## Behavior

- V: the list object keeps the descriptor count at +1032 (0x408) and the descriptors from +1040 (0x410); a memmove at 0x14017AF68 copies 24 bytes per descriptor from manager +0x20 (count at manager +0x18) into them.
- V: it then rebuilds the list object's row widgets (one 144-byte record per descriptor, count at +2240).

## Open questions

? the rest of the screen setup was not read for this sheet.
