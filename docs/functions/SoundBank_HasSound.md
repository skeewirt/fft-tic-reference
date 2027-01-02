# SoundBank_HasSound

- **Address:** `0x1404F6AA0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int __fastcall SoundBank_HasSound(SabFile **bank, bool *out, int number)`
- **Callers:** sub_140099B28
- **Callees:** sub_1404FF070, sub_1404FEFE0, sub_140500610, sub_1404FDC90, sub_1404FE390, sub_1404FDC50, EnterCriticalSection, LeaveCriticalSection

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a loaded sound bank can play a sound number.

## Behavior

- V: a .sab bank: *out = 1 when the sound table has an entry of that number (inside the table, offset not 0xFFFFFFFF) whose kind byte (+4) is not 0; else 0.
- V: when bit 0 of the file header's byte +5 is set (a bank of one sound), entry 0 is taken in place of the number, without a test that it exists.
- V: another file kind (the object's dword +72 not 1): *out = 1 when the number is below the count of its table, or when the file's version is 2 or more and bit 0 of its byte +5 is set.
- V: answers 0; 0x81000000 with no file, 0x81000001 when the file is not ready.
- V: sub_140099B28 (every start of a cue) asks it first: a number the bank does not have marks the player as ended, and nothing is heard.

## Referenced by

- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

Name is ours. See format SoundBankSab.

## Open questions

None recorded.
