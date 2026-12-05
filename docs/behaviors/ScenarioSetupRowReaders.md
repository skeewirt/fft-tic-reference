# ScenarioSetupRowReaders

- **Kind:** observed behaviour
- **Scope:** engine (scenario setup rows, 24 bytes each)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [Scenario_CheckBattleRecord](../functions/Scenario_CheckBattleRecord.md), [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which bytes of a scenario setup row are read and where.

## Behavior

- V: Scenario_CheckBattleRecord reads +0, +1 and +20 (== 0x80 marks a battle record).
- V: ScenarioSetup_ApplyRecord has three loops: over every row g_BattleMapWords[event id] = +18 + (+19 << 10) | (+20 << 8); over rows for +0, +1, +13, +14; and for the matching row +0..+17, +22, +23.
- V: byte +21 is read by no code.

## Open questions

None recorded.
