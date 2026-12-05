# IdSortPair

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An 8-byte list entry {id, sort key} the Collection screen keeps per obtained entry; sorted ascending by the second dword.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="row_id"></a>`0x0` | row_id | `uint32` | V | The Collection row's key (its index in the table). |
| <a id="sort_key"></a>`0x4` | sort_key | `uint32` | V | The row's sort_order (+0x20); PairList_SortBySecond orders by it. |

## Behavior

- V: CollectionLists_Build appends one pair per obtained entry to the list of its category.

## Referenced by

- Written by: [CollectionLists_Build](../functions/CollectionLists_Build.md)

## Notes

The two lists are vectors (begin, end, capacity qwords) inside the screen object.

## Open questions

None recorded.
