# FastForwardMultipliers

- **Kind:** table
- **Area:** [Application and startup](../areas/app-startup.md)
- **Storage:** Executable (constant)
- **Rows:** 3 entries of 4 bytes
- **Held in:** [g_FastForwardMultipliers](../globals/g_FastForwardMultipliers.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Game steps per displayed frame by fast-forward level: 1, 3, 5 (GlobalWork_GetSpeedMultiplier reads rows 1 and 2 only: level 0, and any level outside 1..2, runs one step without reading the table).

## Open questions

None recorded.
