# PauseControlIndex

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [PauseManager_SetControl](../functions/PauseManager_SetControl.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The eight pause controls (Pause columns control_0..control_7, +0x10..+0x17): the index passed to PauseManager_SetControl.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="control_0"></a>0 | `control_0` | `flag bit 0` | V | Bit 0 of the manager's flag dword (+0x18). |
| <a id="control_1"></a>1 | `control_1` | `GUICore mask` | V | Sets or clears bit (pause id - 1) of the dword mask at g_GUICore +2132, for pause ids 1..15. |
| <a id="control_2"></a>2 | `control_2` | `flag bit 2 and a global` | V | Bit 2 of the flag dword; the value is also stored in dword_140C6B1C8. |
| <a id="control_3"></a>3 | `control_3` | `flag bit 3` | V | Bit 3 of the flag dword. |
| <a id="control_4"></a>4 | `control_4` | `flag bit 4` | V | Bit 4 of the flag dword. |
| <a id="control_5"></a>5 | `control_5` | `flag bit 5` | V | Bit 5 of the flag dword. |
| <a id="control_6"></a>6 | `control_6` | `flag bit 6` | V | Bit 6 of the flag dword. |
| <a id="control_7"></a>7 | `control_7` | `flag bit 7` | V | Bit 7 of the flag dword. |

## Behavior

- V: ApplyOn passes each column byte as the value; ApplyOff passes 0 for every index.

## Open questions

? what each flag bit switches off.
