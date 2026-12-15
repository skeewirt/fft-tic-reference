# SoundBank_ReadSoundPreset

- **Address:** `0x1404FD7E0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SoundBank_ReadSoundPreset(SabFile::Sound *sound, DriverSoundPreset *out)`
- **Callers:** sub_1404F7730, sub_140500D90
- **Callees:** strcpy_s

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies one SabFile::Sound header into the driver sound preset used to start playback.

## Behavior

- V: through the ISound virtual table it reads the name (+8), float +28 (+96), u32 +40 (+128), u32 +44 (+136), flags +25 masks (+80->+277, +72->+284), byte +33 (+144->+278), byte +6 (+24->+285), u16 +8 (+16->+288), and copies the name to out+0.
- V: it reads raw header fields for u32 +36 -> out+272, flags +25 bit 4 -> out+276, float +92 if version >= 18 else 1.0 -> out+268, u32 +72 if version >= 7 -> out+280, flags +25 mask 72 -> out+286, bit 8 -> out+287, and byte +81 bits 1/3 if version >= 16/19 -> out+290/+291.
- V: if the header pointer is null it fills the preset with defaults (name empty, +268 = 1.0) and returns -1.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

Name is ours. The wrapper's vtable slot offsets are relative to the ISound table at 0x14063BC58; see format SoundBankSab for the Sound header fields.

## Open questions

None recorded.
