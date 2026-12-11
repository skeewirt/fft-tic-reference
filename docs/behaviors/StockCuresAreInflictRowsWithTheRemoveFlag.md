# StockCuresAreInflictRowsWithTheRemoveFlag

- **Kind:** observed behaviour
- **Scope:** engine (data of the game's tables)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Formula_56_StatusOnlyApplication](../functions/Formula_56_StatusOnlyApplication.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every stock cure is an added-effect (inflict) record whose flag byte holds 0x10 (remove the statuses), named by the ability's action record (byte +0x0B) or by the chemist item record (byte +2); read from the game's own tables 2026-12-10.

## Behavior

- V (data): the records with flag 0x10 and the abilities naming them: 32 Raise, Arise, Revive, Squeal (KO); 38 Esuna, Purification; 55 Harmony, Dispelja, Dispel, Dischord; 79 Salve; 80 Dispelna; 94 Dragon's Gift; 100 Choco Esuna.
- V (data): the chemist item records name records 1 to 8 for items 246 to 253 (Antidote, Eye Drops, Echo Herbs, Maiden's Kiss, Gold Needle, Holy Water, Remedy, Phoenix Down), all with flag 0x10; items 240 to 245 (the Potions, Ethers, Elixir) name record 0.
- V (data): records 26, 28 and 64 also carry 0x10; no ability's action record and no chemist item names them (? their user).

## Open questions

? which code or data uses inflict records 26, 28 and 64.
