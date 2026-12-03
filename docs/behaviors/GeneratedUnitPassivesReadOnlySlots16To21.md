# GeneratedUnitPassivesReadOnlySlots16To21

- **Kind:** observed behaviour
- **Scope:** engine (generated units)
- **Area:** [Unit data](../areas/unit-data.md)
- **Affects:** [Unit_BuildRsmAbilityList](../functions/Unit_BuildRsmAbilityList.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A generated unit's 'random' reaction, support or movement request picks among slots 16..21 of the generic jobs' skillsets only, testing the third learned byte; a passive in another slot is never picked for it.

## Behavior

- V (decompiled): the loop runs slot 16..21 and reads the learned byte at C +164 + 3 x index; the kind test is by id (422..453, 454..485, 486 and above).

## Open questions

None recorded.
