# TurnPanel_CycleStatusIcons

- **Address:** `0x14010DC44`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TurnPanel_CycleStatusIcons(TurnPanel *panel)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Advances each turn panel entry's status icon every 60 ticks.

## Behavior

- V: per entry, the counter at +0xDF10 + 4n; every 60 ticks the entry shows the next status icon (Icon row 0x16 with the status byte; status 39 with a count uses Icon 0x18).
- V: the counter is reset by TurnPanel_FillUnitEntry when its 19th argument is 0 and the drawn copy was 1.

## Referenced by

- Called by: [BattleMain_UpdateFrame](BattleMain_UpdateFrame.md)
- Observed behaviours: [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md)

## Open questions

None recorded.
