# SeadCategory_ApplyVolume

- **Address:** `0x14052D160`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SeadCategory_ApplyVolume(SeadCategory *cat, float volume, float fade, int layer)`
- **Callers:** SoundCommand_ProcessQueue, SoundMacro_RunCommands, sub_14058FE30
- **Callees:** sub_140506D00

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the volume and fade of one category layer, mapping config layer ids and the two built-in layers to the category's 48-byte layer slots.

## Behavior

- V: layer >= 0 maps to slot index layer + 4 (valid while index < cat+224); layer -2 ('SDebug') maps to slot 0; layer -3 ('SUserConfig') maps to slot 1; any other negative layer returns -1 without changing anything.
- V: the selected slot is cat+56 + 48*slot; it calls sub_140506D00(slot, volume, fade, 0, 0, 0.0).

## Referenced by

- Called by: [SoundMacro_RunCommands](SoundMacro_RunCommands.md)
- Observed behaviours: [SeadConfigMixer](../behaviors/SeadConfigMixer.md)
- Reads file formats: [SeadConfigFile](../formats/SeadConfigFile.md)

## Notes

Config category layers 0..4 therefore occupy runtime slots 4..8; the two built-ins occupy slots 0 and 1.

## Open questions

None recorded.
