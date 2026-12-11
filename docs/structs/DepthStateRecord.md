# DepthStateRecord

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One of the 14 depth-state records at g_CharaRenderer +147716 that DrawList_Submit reads for a draw mode's variant number (record index = variant).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="bias_scale"></a>`0x0` | bias_scale | `float` | V | Read at 0x1403CE4C9 and used with the depth bias. |
| <a id="depth_state_word"></a>`0x10` | depth_state_word | `int32` | V | Passed to Gpu_SetDepthState (0x1403CE4A1, 0x1403CE4B9). |
| <a id="byte_20"></a>`0x14` | byte_20 | `uint8` | V | Read at 0x1403CE4B1 and passed with the depth state. |
| <a id="byte_21"></a>`0x15` | byte_21 | `uint8` | V | Read at 0x1403CE4A9 and passed with the depth state. |

## Behavior

- V: the renderer's initialiser zeroes the records (the 14-record loop at 0x1400D4545..0x1400D455B) and no instruction writes any of their fields afterwards, so every variant reads zeros in this build.

## Notes

Bytes +0x04..+0x0F and +0x16..+0x17 are not read. The array is the one the draw mode table's variant column indexes.

## Open questions

? what each variant was meant to select (the records are never given values).
