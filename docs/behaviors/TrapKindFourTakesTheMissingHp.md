# TrapKindFourTakesTheMissingHp

- **Kind:** observed behaviour
- **Scope:** engine (Move-Find trap kind 4)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MoveFind_ApplyTrap](../functions/MoveFind_ApplyTrap.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Trap kind 4 deals the unit's missing HP x (95..105) / 100, then at least 1 and at most 999.

## Behavior

- V: MoveFind_ApplyTrap 0x14030C4D8..0x14030C51D: r8d = a random value % 11 (the multiply by 0xBA2E8BA3 and the subtraction), + 95; the damage word +6 = (max HP - HP) x r8d / 100 (signed), 1 when not above 0, 999 at most.

## Open questions

None recorded.
