# ChronicleColumnsNeverRead

- **Kind:** observed behaviour
- **Scope:** engine (chronicle, lore, world-map, errand, bonus tables)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [CollectionLists_Build](../functions/CollectionLists_Build.md), [WorldSituationBalloon_Layout](../functions/WorldSituationBalloon_Layout.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Columns of the tables read for this round that no code of the game reads (or whose whole table is never fetched). Each was searched through every fetch of the table and every use of the row.

## Behavior

- V: never read: the first dword of every table of this round (Collection, GuidePage, Guide, Book, Chapter, LoreAffiliation, LoreNameAlias, LoreDictionary, UIChroniclePeriod, ZodiacStone, ZodiacStoneOwnerTimeline, Journal, WorldMapProgressInfo, PlaceName, Land, Route, DeepDungeon, Gossip, BattleObjective, ProfitBonusItem, ProfitType, ProfitClientName, SystemBonusItem, SystemBonusSpecialItem, SystemBonusItemContents).
- V: also never read: Collection +0x4; GuidePage +0x4; Guide +0x4; Book +0x4 and +0x24; Chapter +0x4; LoreAffiliation +0x4; LoreNameAlias +0x4; LoreDictionary +0x4 and +0x2C; UIChroniclePeriod +0x4 and +0x8; ZodiacStone +0x4; ZodiacStoneOwnerTimeline +0x4 and the hide-state string +0xC; Journal +0x4; WorldMapProgressInfo +0x4; PlaceName +0x4; Route +0x18; ProfitBonusItem +0x4; ProfitType +0x4; SystemBonusItem +0x14; SystemBonusSpecialItem +0x4.
- ?: the TownImage and EventFlag tables are never fetched by any call whose table id is a constant (a fetch through a computed id would not show).

## Open questions

? whether the unfetched tables are read through a computed id.
