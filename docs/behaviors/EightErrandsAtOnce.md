# EightErrandsAtOnce

- **Kind:** observed behaviour
- **Scope:** engine (the tavern's errand board)
- **Area:** [Errands](../areas/errands.md)
- **Affects:** [sub_1401A161C](../functions/sub_1401A161C.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The tavern refuses a new errand while eight are running.

## Behavior

- V: sub_1401A161C (the errand board's choice) compares g_ErrandActiveCount with 8 (0x1401A16EA): at 8 it shows message 0x20A instead of starting the dispatch (state 6 at +0x734).
- I: the running errands are held in eight slots, so a larger count has nowhere to go.

## Open questions

? the other routines that read g_ErrandActiveCount.
