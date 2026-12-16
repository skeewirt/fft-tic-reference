# SoundSequence_RunCommands

- **Address:** `0x14053B7F0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char SoundSequence_RunCommands(SequencePlayer *player, float seconds, char flag)`
- **Callers:** sub_14053C940
- **Callees:** sub_1404FD370, sub_14052EA70, sub_14058E300, sub_140509D80, sub_1404FFAF0, sub_14053BCD0, sub_14050A7B0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the commands of one playing Sequence: starts and stops its Track, waits, repeats and waits for values.

## Behavior

- V: handles the commands 1 to 10; each one is described in format SoundCommandStreams.
- V: a repeat keeps its start at +240, the repeats left at +244 (-1: for ever) and an active mark at +248. When the byte at +249 is set the end of the repeat no longer jumps back; a stop that lets repeats finish sets it (sub_14053C350).
- V: command 8 reads its value by name from the sound (sub_14053BCD0); a name it does not know itself is looked up among the parameters registered with the driver.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundCommandStreams](../formats/SoundCommandStreams.md)

## Open questions

None recorded.
