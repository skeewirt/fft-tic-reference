# EffectCamera_Step

- **Address:** `0x1403824A4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_Step(void)`
- **Callers:** EffectSequence_Run
- **Callees:** Camera_SetAngles

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the camera one frame along what the last camera keys of an effect asked for, each channel (turn, focus, zoom) for itself.

## Behavior

- V (2027-01-02, code, and every movement run outside the game on all three channels): a channel has a movement (0 = free), the frames it takes, a frame counter k, a start S, an end E and the value now; p = k / frames, from 1 / frames to 1. The value goes to the renderer: angles through Camera_SetAngles, focus to +147596 / +147700, zoom to +147548 / +147660.
- V: 0x200 jumps to E; 0x400 S + (E - S) x (1 - cos(half a turn x p)) / 2; 0x600 the same with a full turn: to E and back to S; 0x800 S + (E - S) x p.
- V: 0xA00 adds E x p to the value every frame, 0xC00 adds E, 0xE00 adds E x (1 - p); the start of the next movement is where it stopped.
- V: 0x1000, 0x1200 and 0x1400 shake: every frame each axis is S plus its own random whole number from -A to A - 1, with A = E x p, E and E x (1 - p). S stays as it was; only 0x1400 ends on S, the other two stop at their last random place.
- V (run outside the game): so after 0x1000 or 0x1200 the next movement starts from S, but a key that counts from 'now' (and focus mode 0x000, which also starts from now) counts from the shaken place.
- V: at the end a channel becomes free (movement 0). Any other movement value of the mask (0x1600 to 0x1E00) is never finished: the channel stays taken until Effect_ClearCurrent.
- V (run outside the game with EffectScript_RunTargetCameraKeys): the key runner runs before this step in a frame and hands over the frames left until the key, so the camera is there in the frame before the key's. Movement 0 and 0x200 leave the channel free at once, so the same key is taken again in every frame until its own; a jump that counts from 'now' (0x0C0) is then added in each of them. Of the game's 36 keys of that kind with a value, 35 are taken for one frame only; the zoom key of effect 96 is added twice.

## State touched

- Calls: [Camera_SetAngles](Camera_SetAngles.md)

## Referenced by

- Called by: [EffectSequence_Run](EffectSequence_Run.md)

## Notes

Name is ours (was sub_1403824A4). EffectSequence_Run calls it after the effect scripts, not while the game is paused.

## Open questions

None recorded.
