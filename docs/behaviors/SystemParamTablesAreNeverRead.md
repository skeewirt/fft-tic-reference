# SystemParamTablesAreNeverRead

- **Kind:** observed behaviour
- **Scope:** engine (data tables)
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The SystemParam (84) and UISystemParam (23) tables are loaded with the other tables, but no code of the game looks either of them up.

## Behavior

- V: every call of the table registry lookup (723 sites) was resolved to its table id from the disassembly (constants, constant plus offset, and registers traced to constants); none is 84 or 23.
- V: every call of the UI table wrappers (222 sites) resolves to a constant; none is 84 or 23. Every call of the row getters takes its table pointer from one of those lookups or from a cache global that only they fill.
- V: no string names a table; the other hash lookups in the code are other maps, not the table registry.
- M: SystemParam has 71 keys (0..70) with 38 distinct float values; UISystemParam has 301 keys (0..300) with 76 distinct float values. I (a coincidence, not a reader): UISystemParam key 68 holds 425.0, the marker speed compiled into WorldMapScreen_StepRouteWalk.

## Open questions

None recorded.
