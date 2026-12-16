# SoundMacro_RunForSlot

- **Address:** `0x140533E10`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int SoundMacro_RunForSlot(SoundBase *sound, int moment)`
- **Callers:** sub_140503750, sub_140504A20, sub_140507800, sub_140507E60, sub_14050FED0, sub_140510C70, sub_1405161E0, sub_14051B370, sub_14051B800, sub_14051C7C0, sub_14051CB20
- **Callees:** sub_14051FEC0, sub_14051FE90, sub_1404FCCA0, sub_140534040, sub_140533B30, SoundMacro_RunCommands

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the driver macro a Sound names for one moment of its life.

## Behavior

- V: the moment chooses the byte of the Sound header that holds the macro's number: 0 start (+0x0A), 1 stop (+0x0B), 2 every update (+0x52), 3 end (+0x4F). Number 0 means no macro.
- V: the macro is looked up by number in the mcr chunk of the driver configuration (format SeadConfigFile) and run by SoundMacro_RunCommands.
- V: a stop macro can hold the stop back: after it ran, the stop goes on only when the sound's state at +36 is not 3 or 4.
- V (data): the stock macros that sounds use: macro 1 saves the volume of category env and takes it to 0.5 over half a second, macro 2 brings it back in the same time, and macro 3 stops a copy of the same sound that is still playing (0.02 s).
- V (data): in sound.sab 494 sounds name macro 1 for the start and macro 2 for the end, and 9 name macro 3 for the start; two UI sounds name macro 3 too. No other stock sound read names one.

## State touched

- Calls: [SoundMacro_RunCommands](SoundMacro_RunCommands.md)

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SeadConfigFile](../formats/SeadConfigFile.md)

## Open questions

None recorded.
