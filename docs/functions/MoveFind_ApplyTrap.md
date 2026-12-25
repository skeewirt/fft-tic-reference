# MoveFind_ApplyTrap

- **Address:** `0x14030C39C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MoveFind_ApplyTrap(BattleUnit *unit)`
- **Callers:** sub_14020435C
- **Callees:** MoveFind_ProbeTile, Battle_ResultReset, Status_FilterPendingSets

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the trap of a unit's tile to the unit as an action result.

## Behavior

- V: makes the unit the acting unit, resets its action result block (+446) and switches on the trap kind reported by MoveFind_ProbeTile.
- V: kind 0 sets a result flag and a value of 256.
- V: kind 0 is Degenerator: the 256 is bit 8 of the result word +18, which Battle_ApplyActionResult reads as one level down (Unit_GrowStats takes the level's stats away).
- V: kind 1 inflicts status 39 Doom; kind 2 inflicts status 35 Sleep; kind 3 deals damage equal to max HP / 5.
- I: kinds 1, 2 and 3 are Death Trap, Sleeping Gas and Steel Needle (matched by effect).
- V: kind 3's damage is the max HP word (+0x32) multiplied by CCCCCCCDh, high half shifted right by 2: max HP / 5 rounded down, stored at result +6 with no clamp (the window is at 0x14030C53B..0x14030C54D).
- V: kinds 4, 5 and 6 also exist here, but the Move-Find flags only produce kinds 0..3. Each sets one bit of the result's status set (in the bit order of kinds 1 and 2: kind 4 status 16 Oil, kind 5 status 24 Poison, kind 6 status 3 Undead); kind 4 also deals the unit's missing HP (max HP - HP) x a random 95..105 / 100 as damage, at least 1 and at most 999.
- I: those bits are statuses 16 Oil, 24 Poison and 3 Undead, by the status byte order.
- V: a status kind first asks Status_FilterPendingSets; when it refuses, the result becomes a miss.
- V: seen live: kind 3 took 10 HP from a 50 HP unit (max HP / 5) and kind 2 left the unit asleep (status 35); the first trap of a battle raises the tutorial page 'Beware of Traps'.

## State touched

- Calls: [MoveFind_ProbeTile](MoveFind_ProbeTile.md), [Status_FilterPendingSets](Status_FilterPendingSets.md)

## Referenced by

- Observed behaviours: [BattleUnitMountLinkByte](../behaviors/BattleUnitMountLinkByte.md), [TrapKindFourTakesTheMissingHp](../behaviors/TrapKindFourTakesTheMissingHp.md)
- Reads tables: [MoveFindItems](../tables/MoveFindItems.md)

## Open questions

?: the exact meaning of kind 0's value; whether anything else can start kinds 4..6.
