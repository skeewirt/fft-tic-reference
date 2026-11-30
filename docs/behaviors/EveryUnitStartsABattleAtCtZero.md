# EveryUnitStartsABattleAtCtZero

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_BuildFromRecord](../functions/Unit_BuildFromRecord.md), [Battle_TurnEngine](../functions/Battle_TurnEngine.md), [UnitWork_BuildFromSave](../functions/UnitWork_BuildFromSave.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every unit starts a battle with CT 0; the first turn goes to whoever reaches 100 first, so by Speed.

## Behavior

- V (code read): three stores give 0: Unit_BuildFromRecord (0x140275CE8, unless rebuilding in place, mode 0x82), Battle_TurnEngine's start (argument 1) for all 21 records (0x14030F0C0, before deployment), and UnitWork_BuildFromSave for the party units placed at deployment (0x140275BF9); the earlier note 'initial CT 1..99' was the level byte.
- V (seen live 2026-11-30, a random battle at Zeklaus Desert): a write watch on unit 0's CT saw the engine's start clear it while deployment loaded and UnitWork_BuildFromSave write a placed unit's; with these stores raised to 50 for a test every unit read CT 50 at deployment and the Speed 6 units took the first turns after 9 ticks (104).

## Open questions

None recorded.
