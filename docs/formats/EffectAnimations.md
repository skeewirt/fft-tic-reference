# EffectAnimations

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [EffectSprite_StepAnimation](../functions/EffectSprite_StepAnimation.md), [EffectEmitter_Spawn](../functions/EffectEmitter_Spawn.md), [Effect_RunStateMachine](../functions/Effect_RunStateMachine.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Section 1 of a battle effect file: the sprite animations. Each is a script the sprite animator steps (EffectSprite_StepAnimation): which frame of the emitter's frame set shows, for how long, in which drawing slot, and where the sprite sits relative to its particle. An emitter names its animation (record +1, format EffectEmitters). The game reads the section from + 4 (g_EffectAnimations); offsets below count from there.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="animation_count"></a>section 1 + 0 | animation_count | `u32` | V | The number of animations (1..15 in the game's files); the game skips it. |
| <a id="script_offsets"></a>+0 | script_offsets | `u16[animation_count]` | V | Where each script starts: EffectEmitter_Spawn points the sprite at + this, for the emitter's animation byte. |
| <a id="frame_step"></a>script step | frame_step | `u8[3]` | V | A first byte 0..127: the frame number, then the hold, then the drawing slot mode. The frame shows until the hold runs out (it drops by 2 every animator step); a hold of 0 leaves the script on this step, so the frame stays for good. |
| <a id="restart"></a>script code 0x81 | restart | `u8` | V | Back to the script's first byte. |
| <a id="set_position"></a>script code 0x82 | set_position | `u8, s16, s16` | V | The sprite's x and y offset from its particle. |
| <a id="move_position"></a>script code 0x83 | move_position | `u8, s8, s8` | V | Added to that offset. |
| <a id="padding"></a>after the last script | padding | `u8[]` | V | Zero bytes to a multiple of 4. |

## Behavior

- V: the codes are read as long as the byte is 0x80 or more; a code other than 0x81..0x83 does not move the position, so the animator reads it again without end and the battle hangs. A script that reaches 0x81 before any frame step hangs the same way.
- V: the drawing slot mode: 1 = the sprite's depth - 8, 2 = slot 8, 3 = slot 382, 4 = slot 16, 5 = depth - 16, anything else the projected depth / 4, clamped to 0..382 (EffectSprite_StepAnimation).
- V (seen live 2026-12-05): a large sprite held with mode 2 drew over the map and the units; the same sprite with mode 3 drew behind the map's rocks and the unit. So a lower slot is drawn in front (I for modes 1, 4 and 5, from that order).
- V (data, 399 game files): every game animation shows a frame before its first 0x81 and ends with 0x81 or a hold-0 step; in most of them a 0x81 follows the hold-0 step and is never reached. 12 emitters of the game's files name an animation past the count.
- V (seen live 2026-12-05): an animation appended as the sixth (one frame step with hold 0) played for an added emitter; section 1 grew with the scripts' offsets and count following.

## Open questions

? the animator's step rate in seconds.
