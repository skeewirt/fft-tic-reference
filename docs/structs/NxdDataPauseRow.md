# NxdDataPauseRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.pause table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="duration_ms"></a>`0x4` | duration_ms | `int32` | V | Read in the code: PauseManager_Tick: the row must have a non-zero +4 (0x1400B471A cmp dword [rax+4],0) and then stores (float)row+4 / 1000.0 into the manager's +16 (0x1400B4730 mov eax,[r10+4]) - a duration in milliseconds. Observed in the stock rows: 0 in every row. |
| <a id="sead_event"></a>`0x8` | sead_event | `int32` | M | Measured over every stock row: Every value is a key of nxd.SeadEvent. Observed in the stock rows: 0 to 9, 4 distinct values. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="control_0"></a>`0x10` | control_0 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x10 (0x1400B4B62) and passes it as the value of PauseManager_SetControl(manager, index=0, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_1"></a>`0x11` | control_1 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x11 (0x1400B4B44) and passes it as the value of PauseManager_SetControl(manager, index=1, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_2"></a>`0x12` | control_2 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x12 (0x1400B4B26) and passes it as the value of PauseManager_SetControl(manager, index=2, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_3"></a>`0x13` | control_3 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x13 (0x1400B4B08) and passes it as the value of PauseManager_SetControl(manager, index=3, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_4"></a>`0x14` | control_4 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x14 (0x1400B4AEA) and passes it as the value of PauseManager_SetControl(manager, index=4, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_5"></a>`0x15` | control_5 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x15 (0x1400B4AC9) and passes it as the value of PauseManager_SetControl(manager, index=5, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_6"></a>`0x16` | control_6 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x16 (0x1400B4AA8) and passes it as the value of PauseManager_SetControl(manager, index=6, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="control_7"></a>`0x17` | control_7 | `uint8` | V | Read in the code: PauseManager_ApplyOn reads row byte +0x17 (0x1400B4A87) and passes it as the value of PauseManager_SetControl(manager, index=7, pause_id, value). Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataPause](../tables/NxdDataPause.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
