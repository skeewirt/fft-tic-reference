# SystemBonusRefreshAndGrant

- **Kind:** observed behaviour
- **Scope:** engine (SystemBonus tables)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [SystemBonus_Refresh](../functions/SystemBonus_Refresh.md), [SystemBonus_Grant](../functions/SystemBonus_Grant.md), [SystemBonusConfirm_FillContents](../functions/SystemBonusConfirm_FillContents.md), [SystemBonusLinkTargets](../registries/SystemBonusLinkTargets.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A system bonus is owned through an entitlement; owning it grants its contents once and may set a situation flag whose removal re-applies unit colours.

## Behavior

- V: the owned state of each of the ten bonuses is kept in a byte pair per bonus; Refresh updates the first byte, Grant uses the second so a bonus is given only once.
- V: a special item whose link names table 120 is a situation flag, not an item; the flags 25, 26 and 27 (the stock colour sets of one character) trigger a colour re-resolve when removed.
- V: the confirm window lists the contents by item name or special-item caption.

## Open questions

? the callers of Refresh and Grant.
