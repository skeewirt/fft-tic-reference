# BattleDialog_SetTextWithArgs

- **Address:** `0x1401401D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleDialog_SetTextWithArgs(void *owner, int textId, const void *args)`
- **Callers:** sub_1400EE640, sub_1400EEC18, sub_1400EF12C, sub_1400EF5DC, sub_1402C53F0
- **Callees:** sub_1401CD750, TextSlot_Apply

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the battle dialog's message to a UI text with format arguments.

## Behavior

- V: on the add-on at owner +160: empties the string at +1376, stores the text id at +1440, copies the argument vector to +1408 and applies the text slot at +1344 (TextSlot_Apply).
- I: the vector's records are the 264-byte format arguments FormatArgs_Push appends (a 256-byte string and a type).

## State touched

- Calls: [TextSlot_Apply](TextSlot_Apply.md)

## Notes

Was sub_1401401D4.

## Open questions

None recorded.
