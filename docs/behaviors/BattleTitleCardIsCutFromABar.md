# BattleTitleCardIsCutFromABar

- **Kind:** observed behaviour
- **Scope:** engine (the place name shown while a battle loads)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapTitle_SetFromMapId](../functions/MapTitle_SetFromMapId.md), [MapTitleLabel_SetText](../functions/MapTitleLabel_SetText.md), [PlaceName_GetText](../functions/PlaceName_GetText.md), [NxdDataMapRow](../structs/NxdDataMapRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The letters of the place name at the start of a battle are cut from a gold bar: a map whose name is empty shows the whole bar.

## Behavior

- V (seen live 2026-12-16): with place_name 0 in the Map row the card is a plain gold bar over the width of the text field for about four seconds; with a name it is the name in that gold.
- V (data): the Map rows without a name are 0, 101, 102, 104 and 116 to 128.
- V (seen live): a Map row can name a PlaceName key the stock table does not have, once the table has that row.

## Open questions

None recorded.
