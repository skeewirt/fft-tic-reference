# g_AbilityEffectNumber

- **Kind:** global
- **Address:** `0x140683500`
- **Type:** `battle action data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

454 x s16 (ability ids 0..453): effect number, -1 = none. Read by Effect_SelectForAbility (bounded 0x1C6), Effect_AbilityHasNoEffect and sub_140210AF0 (unbounded)

## Referenced by

- Described by tables: [AbilityEffectNumbers](../tables/AbilityEffectNumbers.md)
- Observed behaviours: [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Open questions

None recorded.
