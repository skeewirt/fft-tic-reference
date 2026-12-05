# SortieConfirmButtonListUsesRowZeroOnly

- **Kind:** observed behaviour
- **Scope:** engine (sortie confirm window)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SortieConfirmWindow_Fill](../functions/SortieConfirmWindow_Fill.md), [SortieConfirm_Open](../functions/SortieConfirm_Open.md), [SortieConfirm_GetRow](../functions/SortieConfirm_GetRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The sortie confirm window looks its row up again by key 0, so the button caption list of every other SortieConfirm row is never used.

## Behavior

- V: SortieConfirm_Open passes key 0 as the last argument of SortieConfirmWindow_Fill (0x1402478D4); the window fills its captions from SortieConfirm row 0.
- M: row 0 has an empty button list, so the window always shows the default captions of its kind; the lists of the other rows exist in the data but nothing reads them (the same two lines are used by a ContinuousSortieConfirm row, which is read).
- M: the second picture column holds -1 on every row, which selects UI texture row 2.

## Open questions

? whether the key 0 is a leftover.
