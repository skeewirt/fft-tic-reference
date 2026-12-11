# UnitListSortDirection

- **Kind:** observed behaviour
- **Scope:** engine (unit list screen)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [UnitList_Compare](../functions/UnitList_Compare.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The CharacterSortInfo row of the sort kind says whether the unit list sorts in the plain or the reversed order.

## Behavior

- V: row byte +6 (sort_sign) is 0: the comparison result is negated; non-zero: the plain difference of the two keys. The row is chosen by the key kind (0..18); a missing row gives the negated difference.

## Open questions

None recorded.
