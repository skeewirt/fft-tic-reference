# BattleDialog_SetArgs

- **Address:** `0x140140184`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleDialog_SetArgs(void *owner, const void *args)`
- **Callers:** Deployment_ConfirmPlacement, sub_14020D318, sub_14020D428
- **Callees:** sub_1401CD750, TextSlot_Apply

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the battle dialog's current message new format arguments.

## Behavior

- V: on the add-on at owner +160: copies the argument vector to +1408 and applies the text slot at +1344 again; the text id stays.

## State touched

- Calls: [TextSlot_Apply](TextSlot_Apply.md)

## Notes

Was sub_140140184.

## Open questions

None recorded.
