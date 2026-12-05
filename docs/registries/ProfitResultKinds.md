# ProfitResultKinds

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [ProfitResultPanel_Fill](../functions/ProfitResultPanel_Fill.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The kinds of the result record ProfitResultPanel_Fill reads (its dword 1): what the line reports.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="nobonus"></a>0 | `NoBonus` |  | V | Profit line with no bonus item: uses ProfitBonusItem row 0. |
| <a id="book"></a>1 | `Book` |  | V | A book was obtained; the Book title (+0x14) is a format argument. |
| <a id="collection"></a>2 | `Collection` |  | V | A Collection entry was obtained; its title (+0x14) is a format argument. |
| <a id="profitbonus"></a>3 | `ProfitBonus` |  | V | A profit bonus: ProfitType row = value / 3 + 1, column = value % 3. |

## Behavior

- V: after the kind, the gil amount (dword 3) is written to two nodes.

## Notes

Names are ours.

## Open questions

? the callers that build the result record.
