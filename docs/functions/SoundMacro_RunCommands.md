# SoundMacro_RunCommands

- **Address:** `0x140530A00`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int SoundMacro_RunCommands(SoundBase *sound, int moment, command *commands, context *context)`
- **Callers:** SoundMacro_RunForSlot, itself
- **Callees:** sub_140534040, sub_140533B30, sub_140503670, sub_140503700, sub_14052D910, SeadCategory_ApplyVolume, and others

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Interpreter of the driver's macro commands: tests on other playing sounds and changes of volume, pitch and category settings.

## Behavior

- V: the commands 16 to 28 are tests: they pick the playing sounds a condition holds for. Command 18 compares the sounds themselves (bank number and id), so it can find copies of this sound.
- V: the commands 160 to 180 act when the number of sounds picked passes their own comparison (payload +0 how, +1 the number).
- V: 160 stops sounds (payload +2: 0 all picked, 1 the first picked, others choose by a value). 176 sets a category's volume on one layer (+2 category, +3 layer, +4 f32 volume, +8 f32 fade seconds). 179 saves that volume and 180 brings the saved one back (+4 f32 fade seconds).
- V: 170 sets the number a Sound of kind 5 uses when it names no parameter (SoundBase +1460).
- V: a test runs the commands after it in a nested call, for the sounds it picked.

## State touched

- Calls: [SeadCategory_ApplyVolume](SeadCategory_ApplyVolume.md)

## Referenced by

- Called by: [SoundMacro_RunForSlot](SoundMacro_RunForSlot.md)

## Open questions

? the other commands, one by one.
