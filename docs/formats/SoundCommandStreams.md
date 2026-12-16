# SoundCommandStreams

- **Kind:** file format
- **Extension:** `.sab`
- **Area:** [Event system](../areas/event-system.md)
- **Read by:** [SoundSequence_RunCommands](../functions/SoundSequence_RunCommands.md), [SoundTrack_RunCommands](../functions/SoundTrack_RunCommands.md), [SoundBase_StartTrack](../functions/SoundBase_StartTrack.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The two small command lists inside a sound bank. A Sequence's commands say when its Tracks start and stop; a Track's commands move its volume, pitch and panning.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="header"></a>command | header | `struct[4]` | V | u8 type, u8 header size 4, u8 id, u8 payload size. The payload follows, then the next command. |
| <a id="end"></a>sequence 1 | end | `no payload` | V | The Sequence is finished. |
| <a id="start track"></a>sequence 2 | start track | `12 bytes` | V | +0 u32 running number of this command in the bank (0, 1, 2 ... over all Sequences), +4 u16 flag, +6 u16 Track id, +8 f32 duration in seconds. The duration is the stream's length rounded up to whole milliseconds. |
| <a id="wait"></a>sequence 3 | wait | `4 bytes` | V | u32 milliseconds. |
| <a id="stop track"></a>sequence 4 | stop track | `no payload` | V | Ends the Track that command 2 started. |
| <a id="wait at random"></a>sequence 5 | wait at random | `8 bytes` | V | +0 u32 longest, +4 u32 shortest wait, in milliseconds. |
| <a id="repeat: start"></a>sequence 6 | repeat: start | `4 bytes` | V | +0 u16 most, +2 u16 fewest repeats. The part up to command 7 plays once more than the number drawn. All zero: for ever. |
| <a id="repeat: end"></a>sequence 7 | repeat: end | `no payload` | V | Jumps back to command 6 while repeats are left and the sound has not been told to finish. |
| <a id="wait for a value"></a>sequence 8 | wait for a value | `16 bytes` | V | Waits until a named value passes a threshold. +0 u8 1, +1 u8 offset of the name, +4 u8 direction (1 rising, 2 falling, 3 either), +5 u8 state, +8 f32 threshold, +12 f32 previous value. Names: zeroone_slot0, zeroone_slot1, zeroone_distance, zeroone_distance_rate, zeroone_attenuation_rate, or any parameter registered with the driver. |
| <a id="callback"></a>sequence 9 | callback | `2 bytes or more` | V | Calls the sound's event listener (its virtual function 3). +0 u8 number, +1 u8 offset of the data passed with it. |
| <a id="skip by chance"></a>sequence 10 | skip by chance | `4 bytes` | V | f32 chance, 0 to 1. When the draw is below it and the next command is a command 2, that command is skipped. |
| <a id="nothing"></a>track 0 | nothing | `no payload` | V | Skipped. |
| <a id="end"></a>track 1 | end | `no payload` | V | No more commands; the Track keeps its values. |
| <a id="wait"></a>track 2 | wait | `4 bytes` | V | u32 milliseconds. |
| <a id="automation"></a>track 3, 4, 5, 6, 15, 16 | automation | `20 bytes` | V | Moves one value to a target. +0 f32 target, +4 u32 time in milliseconds, +8 u8 easing, +9 u8 random flag, +12 f32 and +16 f32 highest and lowest random target. With the random flag (and command type 2 or more for ids 3 to 6, 1 or more for 15 and 16) the target is drawn between the two and +0 is not used. |
| <a id="easing"></a>automation + 8 | easing | `u8` | V | x runs from 0 to 1. 0: x; 1: 1-(1-x^2)^3; 2: 1-(1-x)^2; 3: x^2; 4: 2^x-1; 5: 2-2^(1-x). |
| <a id="volume"></a>track 3 | volume | `automation` | V | 0 to 1. |
| <a id="pitch"></a>track 4 | pitch | `automation` | V | Playback rate, 1/512 to 2; 1 is unchanged. |
| <a id="pan angle"></a>track 5 | pan angle | `automation` | V | In half turns, -1 to 1; added to the angle the game gives. |
| <a id="pan distance"></a>track 6 | pan distance | `automation` | V | 0 the middle (all speakers), 1 the full direction; a negative value is the opposite side. Multiplied with the game's value. |
| <a id="subwoofer level"></a>track 15 | subwoofer level | `automation` | V | Multiplied with the game's value. |
| <a id="centre speaker share"></a>track 16 | centre speaker share | `automation` | V | Multiplied with the game's value. |
| <a id="random factor"></a>track 7, 8, 9, 10 | random factor | `9 bytes` | V | Changes the result of command 3, 4, 5 or 6, in this order. +0 f32 highest, +4 f32 lowest, +8 u8 mode: 1 add, 2 multiply. |
| <a id="oscillator"></a>track 11, 12, 13, 14 | oscillator | `9 bytes` | V | Swings volume, pitch, pan angle or pan distance, in this order. +0 f32 rate, +4 f32 depth, +8 u8 wave: 1 sine, 2 square, 3 triangle, 4 sawtooth, 5 random; 6 to 9 are 1 to 4 turned over. |
| <a id="pan path"></a>track 17 | pan path | `37 bytes` | V | Moves the sound along a path and sets the pan angle and distance from it. +0 four points (f32 x, f32 y), +32 u32 time in milliseconds, +36 u8 shape: 0 a straight line from the first to the last point, 1 a cubic Bezier curve. |

## Behavior

- V (data): stock Sequences use only the commands 1 to 4.
- V (data): every stock Track holds the same five commands: 3, 4, 15, 16 and 1.
- V (data): nearly every stock Track sets volume 1 and pitch 1 at once. 95 Tracks of sound.sab and 44 of novel.sab set volume 0: they are silent.
- V (data): three sounds of sound.sab vary at each play, in the take for story events only: 71 (volume 0.9 to 1.0, pitch 0.75 to 1.0), 74 and 75 (volume 0.9 to 1.0, pitch 0.85 to 1.05).
- V (data): the commands 15 and 16 have target 0 in every stock Track, so no stock sound reaches the subwoofer or the centre speaker through them.
- V (code): panning has a fifth input, the height, used with 12-channel output only; no command reaches it.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)

## Open questions

None recorded.
