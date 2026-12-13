# tbl_CharacterStateVars

- **Kind:** global
- **Address:** `0x140680E90`
- **Area:** [Unit data](../areas/unit-data.md)
- **Type:** `data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Story characters' state variables: rows of eight bytes (three character numbers, then the scene variable number, each a 16-bit word), read by Party_WriteCharacterStateVar through the variable word; 11 rows, the walk ends at the address 0x140680EEE.

## Referenced by

- Read by: [Party_WriteCharacterStateVar](../functions/Party_WriteCharacterStateVar.md)

## Open questions

None recorded.
