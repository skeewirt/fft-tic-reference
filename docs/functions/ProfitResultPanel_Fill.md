# ProfitResultPanel_Fill

- **Address:** `0x1401A5398`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 ProfitResultPanel_Fill(void *panel, unsigned *result)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the result panel of a profit / bonus line: the bonus item's name or the obtained book / collection title, and the gil amount.

## Behavior

- V: kind (dword 1 of the result) 0 or 3 is a profit: for 3, the ProfitType row key = dword 2 / 3 + 1 and the column picked is dword 2 % 3 (profit_bonus_item +0x8, _2 +0xC, _3 +0x10 = row dword index 2 + remainder); the ProfitBonusItem (242) row of that value gives its name (+0x8) for the text block at +1064.
- V: kind 0 uses ProfitBonusItem row 0 (the 'None' name). Kinds 1 and 2 pass the Book / Collection title (+0x14) as a format argument.
- V: then the gil amount (dword 3) goes to the nodes at +752 and +856.
- I: dword 2 % 3 is a signed remainder, so a negative value would pick dword index 0 or 1 (the unread columns); no caller was seen passing one.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Resolves registries: [ProfitResultKinds](../registries/ProfitResultKinds.md)

## Notes

Name is ours. ProfitType and ProfitBonusItem have no other reader.

## Open questions

? the callers and the meaning of the profit index beyond the divide / remainder.
