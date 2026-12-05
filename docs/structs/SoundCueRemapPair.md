# SoundCueRemapPair

- **Kind:** structure
- **Area:** [Application and startup](../areas/app-startup.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One pair of the sound cue remap list: a cue id and its replacement.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="from"></a>`0x0` | from | `uint32` | V | Source cue id; stock layout (I): (group << 16) \| variant, variant 0..6 in slot order; unused slots hold from = 0. |
| <a id="to"></a>`0x4` | to | `uint32` | V | Replacement sound id (0..0x2B1 playable) or 0xFFFFFFFF = silenced (the lookup returns -1). |

## Behavior

- V: IdRemap_Lookup is the only reader. The block 0x140718C50..0x14071E520 is 0x58D0 bytes = 406 x 56 = 2842 pairs; the rows of seven are only the loop shape: a match in any slot of any row is taken the same way, so the data is one flat ordered list (first match wins). Ids up to 0xA7 skip the search.
- M: 406 rows: 228 with 2 pairs, 60 with 3, 46 with 1, 43 with 4, 16 with 5, 7 with 7, 6 with 6; 1019 real pairs, 986 distinct from ids (33 appear twice: the later copy is dead); 2 rows mix two groups; 2312 slots carry to = -1 including the empty ones. Unused slots (0, 0xFFFFFFFF) trail each row and are never matched (0 <= 0xA7).

## Referenced by

- Read by: [IdRemap_Lookup](../functions/IdRemap_Lookup.md)

## Open questions

None recorded.
