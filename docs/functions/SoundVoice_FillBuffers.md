# SoundVoice_FillBuffers

- **Address:** `0x1405421F0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int SoundVoice_FillBuffers(Voice *voice)`
- **Callers:** sub_140543EE0, sub_140544260
- **Callees:** sub_1404FEFE0, sub_140590DE0, sub_140590A50, sub_140001820, sub_140001550, sub_1400014B0, sub_140001900, sub_1400017E0, sub_140001970, sub_1400011E0, sub_140539E80, sub_14053A210

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Keeps a playing voice supplied: hands the mixer the next piece of the Material's audio until two pieces wait.

## Behavior

- V: PCM: the first piece is the data from the start to the loop's end, each later one the loop again; without a loop it is all the data, once. Nothing is copied or decoded.
- V: ADPCM: one block after the other is decoded into two buffers.
- V: HCA: the decoder is fed frame by frame and gives 128 samples at a time into two buffers of 512 bytes a channel. At the loop's end it goes back to the loop's first frame. With byte +13 of the Material's HCA info set, every frame is first combined by XOR with a 256-byte table.
- V: a loop is followed only when the voice was started with the loop flag (voice +352), which comes with the start request; a Track always sets it (sub_14058F020).
- V (seen live 2026-12-15): for a song in PCM with a loop of 3.000 s the function handed out the loop again every 3.000 s.

## Open questions

None recorded.
