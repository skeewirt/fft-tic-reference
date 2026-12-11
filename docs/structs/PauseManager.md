# PauseManager

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The pause manager: a stack of at most two active pause ids and the eight pause controls they switch (Pause table, nxd 282).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="duration_seconds"></a>`0x10` | duration_seconds | `float32` | V | The top pause's Pause row duration_ms / 1000.0, written each tick by PauseManager_Tick. |
| <a id="ids"></a>`0x14` | ids | `uint8[3]` | V | The pause ids by depth (+0x14 + depth); index 0 is unused, depth 1 and 2 hold the ids. |
| <a id="depth"></a>`0x17` | depth | `uint8` | V | Stack depth, 0..2 (PauseManager_Push refuses a third). |
| <a id="control_flags"></a>`0x18` | control_flags | `uint32` | V | One bit per control index 0..7 (PauseManager_SetControl); index 2 is bit 2. |

## Behavior

- V: Push removes the effects of the pause below before applying the new one; Pop applies the one below again; Tick pops a pause whose row has no duration.
- V: pushing onto an empty stack sets the word at g_CharaRenderer +153012 to 1, emptying it sets it to 0.

## Notes

Functions: PauseManager_Push, _Pop, _Tick, _ApplyOn, _ApplyOff, _SetControl. Registry: PauseControlIndex.

## Open questions

? what the control_flags bits and the g_GUICore +2132 mask switch off.
