# CombatSetRecord

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 88 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One combat set of a party unit: three of them follow each other in the party menu record from +376 (88 bytes each, to the record's end at 640).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="name"></a>`0x0` | name | `char[66]` | I | The set's name, written by the name entry of 'Rename and Save'; an empty name shows 'Combat Set n' (the set view formats one). |
| <a id="items"></a>`0x42` | items | `uint16[5]` | V | The five item words: right hand, left hand, head, body, accessory (CombatSet_Save copies the menu record's +84..+93; CombatSet_Apply puts them on). |
| <a id="abilities"></a>`0x4C` | abilities | `uint16[5]` | V | The five ability words: the job command, the second command, reaction, support, movement (from the menu record's +94..+103; CombatSet_Apply sets words 1..4). |
| <a id="job"></a>`0x56` | job | `uint8` | V | The job byte the set was saved with (menu record +36). |
| <a id="grip"></a>`0x57` | grip | `uint8` | V | 1 when the unit held its weapon in both hands (menu record grip word +64 above 0). |

## Behavior

- V: deleting a set (the set screen's state 1512) zeroes its 88 bytes and clears the applied mark +375.
- V (seen live 2026-12-12): a Duelist set read items 0, 0, 159, 188, 208, abilities 227, 20, 521, 0, 0, job 174.

## Notes

CombatSet_Save, CombatSet_Apply, CombatSet_CountMissing, CombatSet_FreeItems.

## Open questions

? the name's exact length and encoding.
