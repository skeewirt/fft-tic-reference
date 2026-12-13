# g_CrystalRollResult

- **Kind:** global
- **Address:** `0x1411A6AB0`
- **Type:** `data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The crystal pickup roll's result block, written by Unit_RollAbilityLearning: the outcome dword at +0 (-1 nothing on the tile, 2 a crystal, | 1 when something was learned, 4 a chest), the bits learned per job group at +24 + 3 x group, the dead unit's slot at +90, the learned abilities as a 512-bit set at +94, the job each group rolled at +158 + group (0 = not rolled) and each group's own 512-bit set at +177 + 64 x group (19 groups).

## Open questions

None recorded.
