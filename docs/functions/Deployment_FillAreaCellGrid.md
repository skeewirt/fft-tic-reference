# Deployment_FillAreaCellGrid

- **Address:** `0x1402FF440`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int16_t Deployment_FillAreaCellGrid(uint8_t *out)`
- **Callers:** GridScreen_Task, sub_1402FE918, Deployment_LoadAreaPlacement
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Expands the current deployment area's 25-bit cell mask into a 5 x 5 grid in one of four fill orders and writes the 25 cell entries of the area preview into the caller's buffer.

## Behavior

- V: when dword_14186AEA8 is 0 it fills the 5 x 5 byte grid at 0x1437A0420 from the dword at the current placement record's +0 (off_1408ECA60): the mask bits are taken from bit 0 up and stored in the fill order picked by (signed record byte +7) modulo 16. Order 0 fills the grid row by row; order 1 column by column from the last column to the first, each top to bottom; order 2 the whole grid backwards; order 3 column by column from the first column to the last, each bottom to top. Any other value leaves the grid as it was.
- V: then writes 25 entries of 32 bytes (five rows of 160 bytes) from out +16: two position words (stepped by 20 and 10 per cell; the base depends on dword_14186AEA8), byte +4 = 0x28 for a set cell and 0 for an empty one, byte +5 = 0xC0 and a constant dword at +8.
- V: returns the last word written.

## Referenced by

- Reads tables: [DeploymentAreaPlacements](../tables/DeploymentAreaPlacements.md)

## Notes

Decompilation read in full. The name is ours (the database label is sub_1402FF440). The four orders are the same four orientations Deployment_LoadAreaPlacement builds for the cell records; the record byte +7 holds two nibbles there.

## Open questions

? which fill order is which orientation on screen; ? what dword_14186AEA8 selects.
