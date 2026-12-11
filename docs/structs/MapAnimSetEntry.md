# MapAnimSetEntry

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One entry of a map mesh set's animation table (mesh +3111840, 32 entries of 8 bytes): the kind and the animation id of one RefinedBgAnim row.

## Fields

| Offset | Field | Type | Conf | Meaning | Read by | Written by |
|---|---|---|---|---|---|---|
| <a id="kind"></a>`0x0` | kind | `int32` | V | The RefinedBgAnim row dword +4. 0 makes MapAnim_ReadRows return 0 (no animation file); MapAnim_LookupStep accepts the kinds 1, 2, 5, 6 and 7 (a second scan only 6 and 7). | [MapAnim_LookupStep](../functions/MapAnim_LookupStep.md) | [MapAnim_ReadRows](../functions/MapAnim_ReadRows.md) |
| <a id="anim_id"></a>`0x4` | anim_id | `int32` | V | The RefinedBgAnim row byte +8; MapAnim_LookupStep matches it against the animation id it is asked about. | [MapAnim_LookupStep](../functions/MapAnim_LookupStep.md) | [MapAnim_ReadRows](../functions/MapAnim_ReadRows.md) |

## Behavior

- V: MapAnim_ReadRows clears the 256 bytes of the table before filling it (0x1400C795C).

## Open questions

? the meaning of each kind value beyond the accepted set.
