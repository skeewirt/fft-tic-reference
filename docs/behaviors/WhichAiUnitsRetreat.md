# WhichAiUnitsRetreat

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_CheckRetreat](../functions/Ai_CheckRetreat.md), [Ai_PlanStart](../functions/Ai_PlanStart.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

At the start of an AI unit's plan the game decides whether units in Critical or Toad retreat this turn (bit 0x40 of byte 0x141872357).

## Behavior

- V (code read): the retreat plan is taken when that bit is set and the acting unit has Critical or Toad (+0x63 & 3), at 0x140320B9A; or when it has Disable (+0x65 bit 0x04) and its AI profile's byte +4 has bit 0x40.
- V (code read): the profile's bytes +4 and +7 are the battle record's +409 and +412; +412 bit 0x08 keeps a unit from ever retreating.

## Open questions

None recorded.
