# AbilityEventPairs

- **Kind:** table
- **Area:** [Job list and unlock](../areas/job-list.md)
- **Storage:** Executable
- **Address:** `0x14071F090`
- **Rows:** 15 rows of 4 bytes (the last key is 0xFFFF)
- **Keyed by:** walked in order
- **Read by:** [JobChange_PreviewScreenStep](../functions/JobChange_PreviewScreenStep.md)
- **Row layout:** [AbilityEventPair](../structs/AbilityEventPair.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Pairs of (key, event variable) the change-job preview screen walks: each entry whose key equals the selected unit's marker byte writes its event variable with the value 12. Verdict: designer-data.

## Behavior

- V: the only reader is JobChange_PreviewScreenStep (the first key is loaded at 0x140369BB3, later keys by an index at 0x140369C40); the walk ends at the key 0xFFFF.
- V: the compared byte is unit +114 of the selected party unit (0x140369BDF); the variable word is read at 0x140369C25.

## Open questions

? which events the variables are.
