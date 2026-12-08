# SpawnRecordRollsBraveFaithExp

- **Kind:** observed behaviour
- **Scope:** engine (battle units built from a spawn record)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A spawn record whose Brave or Faith is above 100 rolls it 45..74; one whose EXP is above 99 rolls EXP 0..99.

## Behavior

- V: Unit_ApplySpawnRecord: Brave (record +6) above 100 -> 45 + rand15 x 30 >> 15, stored in +0x2B and +0x2A (0x1402765CB..0x1402765DC); Faith (+7) the same into +0x2D and +0x2C (0x140276631..0x140276642); EXP (+0x1C) above 99 -> rand15 x 100 >> 15 into +0x28 (0x140276697).
- V (tested live 2026-12-07, a random battle in the Siedge Weald with the roll changed to 90 + 0..9 and EXP 0..9 in memory): the eight enemies had Brave 90..96, Faith 91..99 and EXP 0..9.

## Open questions

None recorded.
