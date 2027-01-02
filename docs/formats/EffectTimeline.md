# EffectTimeline

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [EffectScript_OpRunTimeline](../functions/EffectScript_OpRunTimeline.md), [EffectScript_RunEmitterTracks](../functions/EffectScript_RunEmitterTracks.md), [EffectScript_RunColourTracks](../functions/EffectScript_RunColourTracks.md), [EffectScript_OpRunTargetTimeline](../functions/EffectScript_OpRunTargetTimeline.md), [EffectScript_RunTargetEmitterTrack](../functions/EffectScript_RunTargetEmitterTrack.md), [EffectScript_RunTargetSoundTrack](../functions/EffectScript_RunTargetSoundTrack.md), [EffectScript_RunTargetScreenFade](../functions/EffectScript_RunTargetScreenFade.md), [EffectScript_RunTargetCasterFade](../functions/EffectScript_RunTargetCasterFade.md), [EffectScript_RunTargetUnitsFade](../functions/EffectScript_RunTargetUnitsFade.md), [EffectScript_RunTargetMapLightFade](../functions/EffectScript_RunTargetMapLightFade.md), [EffectCamera_FindTimelineKey](../functions/EffectCamera_FindTimelineKey.md), [EffectCamera_FindTargetTimelineKey](../functions/EffectCamera_FindTargetTimelineKey.md), [EffectScript_OpJumpAtEffectEnd](../functions/EffectScript_OpJumpAtEffectEnd.md), [EffectScript_OpJumpAfterTargets](../functions/EffectScript_OpJumpAfterTargets.md), [EffectCb_StartTimer](../functions/EffectCb_StartTimer.md), [EffectNxd_LoadRow](../functions/EffectNxd_LoadRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Section 7 of a battle effect file: 6,280 bytes in every game effect, read through g_EffectCameraBlock (and g_EffectTimelineTracks = + 8). A 12-byte header of frame counts, then three timelines: the main timeline that script opcode 0x28 runs (one target's run in an effect that hits its targets one after another) and the lead-in and closing that opcode 0x29 runs before the first target's run and after the last one's. Each has five emitter tracks, sound tracks, four colour tracks and camera keys. Every byte belongs to a field; some files keep values past a track's count and in the unread bytes.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="word0"></a>+0 | word0 | `u16` | V | 3 in every game effect; no reader found. |
| <a id="closing_frames"></a>+2 | closing_frames | `u16` | V | Frames of the closing after the last target's run (EffectScript_OpJumpAfterTargets). |
| <a id="lead_in_frames"></a>+4 | lead_in_frames | `u16` | V | Frames of the lead-in before the first target's run. |
| <a id="spacing"></a>+6 | spacing | `u16` | V | Frames from one target's run to the next: a child script per target is started at this spacing. |
| <a id="word8"></a>+8 | word8 | `u16` | V | 3 in every game effect; no reader found. |
| <a id="length"></a>+10 | length | `u16` | V | Frames of one run of the main timeline (EffectScript_OpJumpAtEffectEnd, EffectCb_StartTimer, the main timeline's camera keys); the last target's run lasts this long. |
| <a id="timeline_emitter_tracks"></a>+12 + 128 t | timeline_emitter_tracks | `EmitterTrack[5]` | V | Track layout (128 bytes): u16 start frames [25] at +0 (phase p runs from start[p] to start[p + 1]), the emitter + 1 of phase p at +50 + p (0 = none), unread +74, the phase word of phase p at +76 + 2 p, unread +124, the count at +126 (s16). The main timeline runs its phases until the effect ends and never reads the count; in every game effect the track's start frame at index count is at or after the length. |
| <a id="timeline_sound_tracks"></a>+652 + 54 t | timeline_sound_tracks | `SoundTrack17[3]` | V | u16 frames per step [17] at +0, a value per step at +34 (above 1: sound slot value - 2), unread +51, the step count at +52. |
| <a id="timeline_colour_tracks"></a>+814 / +1014 / +1214 | timeline_colour_tracks | `ColourTrack[3]` | V | Colour tracks 0 (the screen and every unit), 1 (the caster), 2 (the targets), 200 bytes each: u16 durations [33] at +0 (8 x duration frames, 1 for 0), signed r g b at +66 + 3 s, a mode byte at +165 + s (bit 7 starts a fade with mode & 0x7F), the count at +198; steps 0..count - 2 run. |
| <a id="timeline_map_light_track"></a>+1414 | timeline_map_light_track | `MapColourTrack` | V | Colour track 3, the light colours of the map, 300 bytes: durations at +0, signed r g b at +66 + 3 s, unsigned r2 g2 b2 at +165 + 3 s, the mode at +264 + s, unread +297, the count at +298. |
| <a id="timeline_camera_keys"></a>+1714 | timeline_camera_keys | `CameraKeys17` | V | s16 key frames [17] at +1714, rotation x y z at +1748 + 6 k, focus x y z at +1850 + 6 k, vector x y z at +1952 + 6 k, a mask per key at +2054 + 2 k (bits 0..2: the channels the key sets, 1 rotation, 2 focus, 4 vector = the zoom, 4096 = 1; bits 5..8 what its numbers are added to, 9..12 the movement; bits 3 and 4 are set in some keys and not read), the last key index at +2088 (-1 none). The per-target runs use these keys too. |
| <a id="lead_in_emitter_tracks"></a>+2090 + 128 t | lead_in_emitter_tracks | `EmitterTrack[5]` | V | The track layout above; the per-target runner starts phases 0..count (so start[count + 1] ends the last). |
| <a id="closing_emitter_tracks"></a>+2730 + 128 t | closing_emitter_tracks | `EmitterTrack[5]` | V | As the lead-in tracks. |
| <a id="lead_in_sound_tracks"></a>+3370 + 30 t | lead_in_sound_tracks | `SoundTrack9[3]` | V | u16 frames [9] at +0, values at +18, unread +27, the step count at +28. |
| <a id="closing_sound_tracks"></a>+3460 + 30 t | closing_sound_tracks | `SoundTrack9[3]` | V | As the lead-in sound tracks. |
| <a id="lead_in_colour_tracks"></a>+3550 / +3750 / +3950 / +4150 | lead_in_colour_tracks | `colour tracks` | V | Colour tracks 0..2 (200 bytes) and 3 (300 bytes) of the lead-in. |
| <a id="closing_colour_tracks"></a>+4450 / +4650 / +4850 / +5050 | closing_colour_tracks | `colour tracks` | V | Colour tracks 0..3 of the closing. |
| <a id="lead_in_camera_keys"></a>+5350 | lead_in_camera_keys | `CameraKeys21` | V | Key frames [21] at +5350, rotation +5392, focus +5518, vector +5644 (6 bytes a key), masks +5770, the last index +5812. |
| <a id="closing_camera_keys"></a>+5814 | closing_camera_keys | `CameraKeys21` | V | Key frames at +5814, rotation +5856, focus +5982, vector +6108, masks +6234, the last index +6276. |
| <a id="tail"></a>+6278 | tail | `u16` | V | 0 in every game effect. |

## Behavior

- V: the phase word of an emitter phase (EffectScript_StartTimelinePhase, EffectScript_StartTargetPhase): bits 0..2 a callback slot + 1 (0 = spawn the phase's emitter each frame), 0x08 the caster instead of the targets, 0x10 their result label, 0x20 their status visuals, 0x40 their reaction, bits 8..15 an action number for the unit.
- V: the effect's RefinedVFXCameraControl row (nxd) can switch the lead-in and closing camera keys off (byte +14: both last indexes -1), zero their rotation axes and shift their focus points as the effect loads.
- V: a camera key has one mask for all its channels. What bits 5..8 add the numbers to is on the sheets EffectCamera_SetAnglesTarget, EffectCamera_SetFocusTarget and EffectCamera_SetVector, the movements of bits 9..12 on EffectCamera_Step. The key's frame is when the movement ends: it begins as soon as the channel is free.
- V (data, 399 game files): most keys move with 0x400 (smooth at both ends); shakes (0x1000 to 0x1400) are used for the focus only, 0xC00 by two effects (33 and 35) to spin the camera, 0xE00 by none. Seven keys name a mode their channel does not know, and that channel does nothing: the turn in effects 65 (0x080), 160, 384 and 408 (0x180), the focus in effect 95 (0x020), the zoom in effects 27 (0x020) and 66 (0x1C0).
- V (seen live 2026-12-05, the Potion's effect with its section 7 changed in the file, played by a self-cast ability): with colour tracks 0 and 3 and the camera keys emptied the picture neither darkened nor zoomed (the Potion's own darken it and zoom in); a colour track 2 step of r g b 31 0 0 tinted the target red; the phase with word 0x30 moved to frame 90 showed the status label about two seconds after the sparkles; with only colour track 0 changed to a step of r g b 31 0 0 (track 3 emptied) the whole battlefield, map and units, turned red while the effect played, while its other tracks played as before.
- V (seen live 2026-12-05, an effect whose script runs its target through opcode 0x29, with 90 lead-in and 90 closing frames): a lead-in colour track 0 step to r g b 31 0 0 turned the map and the other units red while the caster was still in its casting pose, and a closing colour track 0 step to r g b 0 0 31 turned them blue after the action; in both the caster, who was also the only target, kept its own colours.
- V (data, 399 game files): section 7 is 6,280 bytes in all; words +0 and +8 are 3 and the tail 0 in all; 858 main-timeline emitter tracks hold values past their count; one closing sound track's count is -32640 (0x8080) and 30 sound tracks fill their unread byte with 0x80.

## Open questions

? what the unit's action number starts; ? what word0 and word8 were for; ? why the caster kept its colours under the lead-in and closing screen fades.
