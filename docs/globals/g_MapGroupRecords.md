# g_MapGroupRecords

- **Kind:** global
- **Address:** `0x14114B1B0`
- **Type:** `battle`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

9 records of 168 bytes, one per group of the battle map's model (0 the map, 1 to 8 its moving pieces): the group's matrix from +0, the first textured triangle and quad (u32 each) at +40 and +44, the first plain triangle and quad at +48, the counts in the same order at +56, +60 and +64. The per-face records of all groups lie one after another in these ranges.

## Referenced by

- Observed behaviours: [MapSquaresAreLookedForInTheMapsOwnGroup](../behaviors/MapSquaresAreLookedForInTheMapsOwnGroup.md)

## Open questions

None recorded.
