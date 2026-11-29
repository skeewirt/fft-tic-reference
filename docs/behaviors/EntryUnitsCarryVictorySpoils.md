# EntryUnitsCarryVictorySpoils

- **Kind:** observed behaviour
- **Scope:** engine (scripted battle entries)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleSpawnEntry](../structs/BattleSpawnEntry.md), [UnitWorkRecord](../structs/UnitWorkRecord.md), [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md), [BattleSpoils_Collect](../functions/BattleSpoils_Collect.md), [BattleSpoils_Award](../functions/BattleSpoils_Award.md), [sub_1402C53F0](../functions/sub_1402C53F0.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Each unit of a scripted battle can carry one item and some gil that the party gets when the battle is won; the battle also pays gil for the levels of the units it placed on the enemy side.

## Behavior

- V: Battle_PlaceEntryUnits copies the entry's byte +30 into unit word +404 and byte +31 into unit +406 for each unit it builds.
- V: on the victory page (sub_1402C53F0), BattleSpoils_Award lists the item of every unit on the field (+437 = 1..254) and pays 100 gil per point of byte +406 into scene variable 44 (the gil); an item already held 99 times pays a quarter of its price instead.
- V: the page then adds the level gil: 100 x the levels of the placed units not on the player side, plus the EntryNo column gil_bonus_by_mode for the play mode; below 0 it pays 0.
- I: units the game leaves off the field (lost coin flip, over the budgets) give nothing, since only records with +437 in 1..254 are listed.

## Open questions

? whether a unit KO'd and taken off the field (crystal, chest) still gives its spoils: by the code it gives them only while its +437 stays 1..254 (not seen).
