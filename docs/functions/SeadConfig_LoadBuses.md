# SeadConfig_LoadBuses

- **Address:** `0x140528260`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `__int64 __fastcall SeadConfig_LoadBuses(AudioDriver *driver, AudioDriverConfig *config)`
- **Callers:** sub_1404FA7D0
- **Callees:** sub_14051F700, sub_14051FF30, sub_1404FCDE0, sub_1404FCCA0, memset, sub_14051FFA0, sub_140521330, sub_140520DA0, sub_14051F6B0, sub_14051F770, sub_140569770, sub_140574FA0, sub_140521320, sub_140570BE0, InitializeCriticalSectionEx, sub_140570630, sub_140572280, sub_140572A30, sub_140573630, sub_140574110, sub_140574820, sub_140577E40, sub_14057BDC0, sub_14057EFB0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the driver's bus graph from the bus chunk: one 320-byte Audio::Bus per record, resolving output routes, sends, volumes and effects.

## Behavior

- V: reads the bus chunk with sub_14051F700 and iterates its records with sub_14051F6B0; the record count is added to driver+16 and a pointer array is allocated at driver+8.
- V: each bus record has +1 bus id, +2 header size 48, +4 signed output route (255 = master, 254 = analysis, else target bus id), +5 effect count, +6..+9 send bus ids with count at +10, +12 float volume and +16..+28 send volumes; the name follows at +48 and effect records at +64.
- V: for each bus it creates a 320-byte runtime object with vtable Audio::Bus_14063D6C0, copies name and id, resolves the output route against the bus table (special handling of route codes 253/254/255), adds up to four sends from +6..+9 with the matching +16..+28 volumes, and builds effects with sub_14051F770.
- V: stock buses: Master (0), BGM/SE/VOICE_Analysis (1..3), SpeedChange_SE (4), SpeedChange_VOICE (5), BGM (6), VOICE_Reverb (7), NormalSpeed_SE (8), NormalSpeed_VOICE (9); each analysis bus and SpeedChange_SE/VOICE_Reverb/SpeedChange_VOICE carries one effect.

## Referenced by

- Observed behaviours: [SeadConfigMixer](../behaviors/SeadConfigMixer.md)
- Reads file formats: [SeadConfigFile](../formats/SeadConfigFile.md)

## Notes

Partial read: the setup and routing/send/effect loops were read; the effect class construction tail and the effect payload semantics were not decoded.

## Open questions

? the exact effect payload layout and what each bus effect parameter computes; ? the meaning of bus header byte +11.
