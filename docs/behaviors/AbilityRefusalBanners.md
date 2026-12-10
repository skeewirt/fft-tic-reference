# AbilityRefusalBanners

- **Kind:** observed behaviour
- **Scope:** Battle command lists (abilities, items)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleMenu_ConfirmListEntry](../functions/BattleMenu_ConfirmListEntry.md), [BattleMenu_BuildCommandList](../functions/BattleMenu_BuildCommandList.md), [CMesId_IsErrorBanner](../functions/CMesId_IsErrorBanner.md), [ErrorBanner_Show](../functions/ErrorBanner_Show.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

When a battle list entry may not be used now, the game names the reason with one of its message rows that carry the error_banner byte (2001..2037, 18000, 18001; 21 rows), shown as the timed red banner.

## Behavior

- V: the rows used for abilities: 2005 (nothing usable in the command), 2008 (insufficient MP), 2009 (Silence), 2007 (Toad).
- V: BattleMenu_ConfirmListEntry picks rows 2008 and 2009 and the item-list rows 2011..2013 when an entry is confirmed; the command list builder picks 2005 when a command has nothing usable.
- V: the list greys an entry (flag word 8) for MP only when it has a charge time (or the set is 0x45), so an ability with no charge time and too little MP is shown normally and refused with row 2008 when picked; a charged one is greyed, and picking it opens a prompt (code 0x800A).

## Notes

Rows 2005 and 2007 are named from the message text and the call sites that pick them; the other rows are read in BattleMenu_ConfirmListEntry.

## Open questions

? which of the 21 error_banner rows other code paths use.
