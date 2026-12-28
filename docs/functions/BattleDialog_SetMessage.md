# BattleDialog_SetMessage

- **Address:** `0x14014024C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleDialog_SetMessage(void *owner, const BattleMsgDescriptor *message, const void *args)`
- **Callers:** BattleMsg_AskYesNo, sub_1400E6E98, sub_1400E70AC, sub_1400E7358, sub_1400E760C, sub_1400EF9EC, sub_140209F40
- **Callees:** BattleMsg_TextFromDescriptor, sub_14028F728, sub_1401CD750, TextSlot_Apply

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the battle dialog's message to the text of a battle message.

## Behavior

- V: on the add-on at owner +160: BattleMsg_TextFromDescriptor gives the text; it is copied into the string at +1376 with the text id at +1440 set to 0, the argument vector is copied to +1408 and the text slot at +1344 is applied (TextSlot_Apply). No text: nothing changes.
- V (seen live 2026-12-27): the question before a ride is the descriptor {0, 2, 16, 4}.

## State touched

- Calls: [BattleMsg_TextFromDescriptor](BattleMsg_TextFromDescriptor.md), [TextSlot_Apply](TextSlot_Apply.md)

## Referenced by

- Called by: [BattleMsg_AskYesNo](BattleMsg_AskYesNo.md)

## Notes

Name is ours (was sub_14014024C).

## Open questions

None recorded.
