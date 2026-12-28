# Battle_PlaceEntryUnits

- **Address:** `0x14027128C`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int Battle_PlaceEntryUnits(uint8_t *entries, ?, uint32_t *dwords, const uint8_t **rows)`
- **Callers:** Battle_BuildEntryUnits
- **Callees:** Unit_BuildFromRecord, Unit_ResolvePreviewShape, sub_140278E0C, sub_140271178, sub_140271844, LookQueue_Add, SceneVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds battle unit i (g_PreviewUnitTable + 512 x i) from entry i for the 16 entries of a battle, decides who is placed and queues each placed unit's look.

## Behavior

- V: first stores into byte_140D405AB the highest byte +29 of the save records in use (+1 not 0xFF), capped at 99 (Unit_ApplySpawnRecord bases random and relative levels on it).
- V: for i = 0..15: unit +444 = i, unit +504 = dwords[i], g_CurrentSpawnEntry = entry i; an entry whose byte 0 is 0 leaves the unit empty (+1 and +437 = 0xFF).
- V: otherwise +1 = i, +437 = 1 and Unit_BuildFromRecord(unit, entry, 0, 0, rows ? rows[i] : null): the entry's OverrideEntryData row is the fifth argument.
- V: then the shape (Unit_ResolvePreviewShape) goes to +399, the palette to +400, +401 is the entry's byte +32 unless 0xFF (else a counter from 0xFE down), and the entry's bytes +25..+27, +30, +31 give +79..+81, +404 and +406.
- V: team bits +5 & 0xC0 and sub_140271178 / sub_140271844 decide whether the unit is kept; a kept unit is queued with LookQueue_Add (sprite 27 becomes 36 when scene variable 39 is 388 and +444 is 1).
- V: the presence bits (work +5 & 0xC0, from the entry's byte +24; the decompiler shows them as a masked and shifted value, so 0x80 is the top-bit pattern of the pair): 0x00 leaves the unit off the field (+437 = 0, +1 = 0xFF, tile kept) unless the dword at 0x142FF9E2C is 1 and a preview unit with the same marker exists, in which case it is placed; 0x40 lets one random bit choose; 0x80 places it (sub_140271178, sub_140271844 and the placement count cap may still drop it); 0xC0 builds the unit and queues its look but leaves +1 = 0xFF and +437 = 0 and does not count it.
- V: an entry byte +32 other than 0xFF goes to work +401; otherwise +401 comes from a running counter that starts at 0xFE.
- V (2026-12-26): the running number for entries without an event number (0xFE and down) skips the numbers the other entries bring themselves.
- V (seen live 2026-12-28): the answer of Unit_BuildFromRecord is not looked at. An entry that asks for a guest record (+1 bit 3) which no save record holds stands on the field with every value 0: job 0, HP 0 of 0. On the first turn an AI unit plans, Battle_AITurnRun divides by that greatest HP (0x14038A844) and the game closes.

## State touched

- Calls: [Unit_BuildFromRecord](Unit_BuildFromRecord.md), [Unit_ResolvePreviewShape](Unit_ResolvePreviewShape.md), [LookQueue_Add](LookQueue_Add.md), [SceneVar_Read](SceneVar_Read.md)
- Writes: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_CurrentSpawnEntry](../globals/g_CurrentSpawnEntry.md)

## Referenced by

- Appears in flows: [ScriptedBattleUnitsFromEntries](../flows/ScriptedBattleUnitsFromEntries.md)
- Called by: [Battle_BuildEntryUnits](Battle_BuildEntryUnits.md)
- Observed behaviours: [BattleUnitOnFieldByte](../behaviors/BattleUnitOnFieldByte.md), [BattleUnitTableIsSixteenEntriesPlusFiveJoiners](../behaviors/BattleUnitTableIsSixteenEntriesPlusFiveJoiners.md), [BattleUnitTableListsEnemyRowsThatAreNotOnTheField](../behaviors/BattleUnitTableListsEnemyRowsThatAreNotOnTheField.md), [BattleUnitsAreFixedAtLoadAndRevealedLater](../behaviors/BattleUnitsAreFixedAtLoadAndRevealedLater.md), [DeploymentPlacedIndicesReaders](../behaviors/DeploymentPlacedIndicesReaders.md), [EmptyUnitRecordsKeepTheirNumber](../behaviors/EmptyUnitRecordsKeepTheirNumber.md), [EntryUnitsCarryVictorySpoils](../behaviors/EntryUnitsCarryVictorySpoils.md), [EntryUnitsShareADistinctLookBudget](../behaviors/EntryUnitsShareADistinctLookBudget.md), [EventScriptsNameUnitsByARecordByte](../behaviors/EventScriptsNameUnitsByARecordByte.md), [NewGameCadetsJoinFromEntryKey392](../behaviors/NewGameCadetsJoinFromEntryKey392.md), [OnlyTenDistinctLooksDrawCorrectly](../behaviors/OnlyTenDistinctLooksDrawCorrectly.md), [SlotIndexCarriersAreBytesAndFiveBits](../behaviors/SlotIndexCarriersAreBytesAndFiveBits.md), [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md), [StockBattleEntryListsHoldAtMostSixteenUnits](../behaviors/StockBattleEntryListsHoldAtMostSixteenUnits.md), [UnitEventFlagWord](../behaviors/UnitEventFlagWord.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

So battle slot i is always built from entry i, and its OverrideEntryData row is the same row index i of the battle key. The count of kept units is limited by scene variable 57 (7 + 9 - value).

## Open questions

? the exact placement rules of sub_140271178 and sub_140271844 (not read).
