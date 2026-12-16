# RandomSound_SelectTakes

- **Address:** `0x14053EDF0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int RandomSound_SelectTakes(RandomSound *sound, start *request)`
- **Callers:** none direct: virtual function 32 of RandomSound, called by Sound_CreateFromBank
- **Callees:** sub_140505A70, sub_140503700, sub_1404FDB80, sub_1404FD750, sub_1404FDC00, sub_1404FDB30, sub_1404FDAB0, sub_1404FD7A0, sub_1404FFAF0, sub_1404FE360, sub_1404FE3C0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Start function of a Sound of kind 2: chooses which of its takes will play.

## Behavior

- V: runs the common start (sub_140505A70), then walks the takes in order and joins neighbours with the same group number (Sequence +0x11) into groups.
- V: every group whose first take has weight 0 (Sequence +0x10) is chosen.
- V: one weighted group is chosen: a roll of 0 to 100, both included, against the running total of the weights.
- V: if that group is the one played last (Sound +1) and flag 0x20 of Sound +0x19 is clear, the heaviest other group takes its place; on a tie the first one.
- V: the choice is written to Sound +1 in the loaded bank, so it is remembered as long as the bank stays loaded. The chosen takes go to the list at +1560, which SoundBase_LoadSequences reads.

## Referenced by

- Observed behaviours: [SoundTakeSelection](../behaviors/SoundTakeSelection.md)

## Open questions

None recorded.
