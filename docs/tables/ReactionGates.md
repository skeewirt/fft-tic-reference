# ReactionGates

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x14067F730`
- **Rows:** 32 bytes
- **Keyed by:** reaction id 422..453
- **Held in:** [g_ReactionGateTable](../globals/g_ReactionGateTable.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One byte per reaction id: the kind of result (low two bits), whether it lands on the unit itself (0x04) or on its action's own targets (0x08), whether it is only shown (0x10) or sets off an action (0x20).

## Open questions

None recorded.
