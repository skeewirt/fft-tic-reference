# PairList_SortBySecond

- **Address:** `0x1401CCCAC`
- **Area:** [Math](../areas/math.md)
- **Prototype:** `void PairList_SortBySecond(void *begin, void *end, int depth)`
- **Callers:** CollectionLists_Build
- **Callees:** sub_1401CDAC8, sub_1401CE710

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sorts 8-byte pairs {u32 a, u32 b} ascending by the second dword (an introsort).

## Behavior

- V: below 32 entries an insertion sort comparing the second dwords; otherwise a partition (sub_1401CDAC8) and recursion, with a heap sort (sub_1401CE710) when the depth budget (the third argument) runs out.

## Referenced by

- Called by: [CollectionLists_Build](CollectionLists_Build.md)

## Notes

A generic helper; only the Collection lists were seen to use it here.

## Open questions

None recorded.
