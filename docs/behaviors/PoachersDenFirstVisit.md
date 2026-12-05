# PoachersDenFirstVisit

- **Kind:** observed behaviour
- **Scope:** engine (Poachers' Den, a settlement's town menu)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [TownMenu_BuildItems](../functions/TownMenu_BuildItems.md), [PoachStock_Add](../functions/PoachStock_Add.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The town menu lists 'Poachers' Den' (its fourth item) in a settlement whose Town row has poachers_den set once event variable 144 is non-zero; the first visit plays a tutorial page and the tradesman's lines and gives one chocobo carcass.

## Behavior

- V (TownMenu_BuildItems): item 47200 when event variable 144 is non-zero and the settlement's Town row byte 50 (town.poachers_den) is set: Dorter (9), and settlements 12 and 14.
- V (seen 2026-12-04, Dorter, variable 144 set to 1 in memory): tutorial page 'Poachers' Dens', the tradesman's lines, 'You obtained a chocobo carcass!' (poach id 1 held 1), then the Den's top menu: Process Carcasses / Sell Carcasses.
- V (seen 2026-12-04): processing the first carcass shows 'Welcome, Poacher complete.' (an achievement).
- V (seen): Process Carcasses lists every held carcass with its processed item, the party's equipped / held count and the fee (PoachItem price); processing takes the fee and gives the item; Sell Carcasses lists the same with the sale price (PoachItem sell_price) in the item shop's sell layout.

## Open questions

? what sets variable 144 in the story.
