# GlossaryList_OnOpenEntry

- **Address:** `0x1401706F0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 GlossaryList_OnOpenEntry(void *screen, int *msg)`
- **Callers:** not recorded
- **Callees:** LoreDictionary_CurrentRow, LoreDictionary_GetCategory, sub_1400DF354

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Bookkeeping when a glossary entry is opened: clears its new mark, remembers its page, and reports a first look at a person.

## Behavior

- V: for the opened entry index (below 150): clears the new-mark word at [g_GameUIManager] + 7178 + 2 x index and stores the current page row (LoreDictionary_CurrentRow) at + 7478 + 2 x index.
- V: when the stored word was negative (never opened) and LoreDictionary_GetCategory is 1 (person), sends the glossary notification message (the achievement hook) through sub_1400DF354.

## State touched

- Calls: [LoreDictionary_CurrentRow](LoreDictionary_CurrentRow.md), [LoreDictionary_GetCategory](LoreDictionary_GetCategory.md)

## Notes

Part read: the screen's other messages were not followed. Name is ours.

## Open questions

None recorded.
