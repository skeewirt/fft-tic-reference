# UIModal_SortByPriority

- **Address:** `0x1400FEDF8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIModal_SortByPriority(UIModalRecord *first, UIModalRecord *last, size_t count)`
- **Callers:** UIModal_BuildRecords
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sorts the 28-byte modal records by priority (record +0x14, UIModal +8), highest first.

## Behavior

- V: an introsort over 28-byte elements with an insertion step for short runs; a record moves to the front when its key is greater than the first one's (0x1400FEDF8 ...).
- V (seen live 2026-12-11): the list in memory runs 300, 202, 201, 200, 104, 104, 103, ... 100.

## Notes

Name is ours (IDB: sub_1400FEDF8).

## Open questions

None recorded.
