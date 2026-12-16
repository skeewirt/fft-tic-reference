# SoundVoice_Start

- **Address:** `0x140542CE0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int SoundVoice_Start(Voice *voice, start *request)`
- **Callers:** sub_14052F0A0
- **Callees:** sub_1404FEFE0, sub_140590DE0, sub_140001000, sub_140001240, sub_1400014B0, sub_140001550, sub_140001900, sub_14058C090, sub_14053A0D0, sub_14053A700, Sound_GetOutputBuses, sub_140520EF0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Prepares one voice to play a Material: opens its stream by codec, jumps to the start time, and creates the mixer's source voice with the buses.

## Behavior

- V: the Material's codec byte (+5) is 1 PCM, 2 ADPCM or 7 HCA; any other value ends in the voice's error state (4). Both kinds of bank, in memory and streamed, take all three.
- V: the source voice gets the Material's sample rate (+8) and channel count (+4), and the sample form: 1 signed 16-bit for PCM and ADPCM, 2 float for HCA.
- V: a start time (request +40, seconds) becomes a sample; in a looping Material it wraps inside the loop, else a time past the end ends the start with 3.
- V: an HCA stream opens the decoder with the HCA header; with byte +12 of the Material's HCA info set, the HCA mixer decodes it instead.
- V: the buses come from Sound_GetOutputBuses; the Sound's and the Track's own effects (types 3 and 6) are put on the voice.

## State touched

- Calls: [Sound_GetOutputBuses](Sound_GetOutputBuses.md)

## Open questions

None recorded.
