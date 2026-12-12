# g_PartyUnitCount

- **Kind:** global
- **Address:** `0x1437414A8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Type:** `int16`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How many party menu records g_PartyUnits holds: the party walks of the menus run 0 .. this - 1.

## Behavior

- V: Party_FindItemWearer searches the equipment words of units 0 .. g_PartyUnitCount - 1; Party_WriteBackAll writes back the same records.

## Notes

Named from its readers (2026-12-12).

## Open questions

? its writer.
