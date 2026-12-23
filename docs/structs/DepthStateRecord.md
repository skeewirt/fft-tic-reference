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

- V (corrected 2026-12-23): the constructor zeroes the records and CharaRenderer_Init (0x1400D4672..0x1400D47F6) then fills them; an earlier reading said nothing did.
- V (code, and read live 2026-12-23): test / write / compare / bias: 1 yes / no / less; 2 and 3 yes / yes / less; 4 yes / yes / always; 5 yes / yes / always, bias -150 (or the map row's); 6 off; 7 and 8 yes / yes / always; 9 yes / no / less; 10 yes / no / less, bias -240; 11 yes / yes / less; 12 yes / yes / always; 13 yes / no / less, bias -240.
- V (code): when renderer dword +153008 is 1 (0 when read live), variants 4 to 8 compare with less instead of always, 5 and 6 with a bias of -10.

## Notes

Bytes +0x04..+0x0F and +0x16..+0x17 are not read by DrawList_Submit. The array is the one the draw mode table's variant column indexes; the same records are described as CharaRendererLayerStates.

## Open questions

? who sets renderer +153008.
