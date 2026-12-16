# Sound_GetOutputBuses

- **Address:** `0x140541D10`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int Sound_GetOutputBuses(Voice *voice, BusSend *list, int *count)`
- **Callers:** sub_140542CE0
- **Callees:** sub_14051D860, sub_14051A790, sub_14052EA70, sub_14058DBE0, sub_14053BEA0, sub_1405280D0, sub_1404FA6C0, sub_140522050, sub_1404FA6E0, sub_140528130

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the mixer buses one voice plays into, each with its volume.

## Behavior

- V: an output mask comes with the start request. When its bit 1 is set, the Sound header's own mask (+0x22) decides: header bit 1 gives the request's bit 2, header bit 2 gives bit 4 and header bit 8 gives bit 16.
- V: request bit 2 gives the Sound's bus (+0x20) at volume 1, or bus 0 when the configuration has no bus with that id, and then each send (count +0x44, bus ids +0x30, volumes +0x34).
- V: the bits 4, 8 and 16 give outputs the driver makes itself, outside the configuration's buses. Output 8 falls back to the normal bus when the audio device does not offer it, and output 16 is left out.

## Referenced by

- Called by: [SoundVoice_Start](SoundVoice_Start.md)
- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Open questions

None recorded.
