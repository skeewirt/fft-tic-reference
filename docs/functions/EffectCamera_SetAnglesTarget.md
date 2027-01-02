# EffectCamera_SetAnglesTarget

- **Address:** `0x140381C08`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectCamera_SetAnglesTarget(short mask, int target, int frames, short angles[3])`
- **Callers:** EffectScript_OpRunTimeline, EffectScript_RunTargetCameraKeys
- **Callees:** SceneUnit_GetTile, EffectCamera_TurnForTile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets where the effect camera's three angles (viewing angle, direction, roll; 4096 a turn) shall end, from a camera key, by bits 5..8 of the key's mask.

## Behavior

- V (2027-01-02, code, and run outside the game for all 16 values): 'now' is the renderer's angle words (g_CharaRenderer +147676 / +147678 / +147680), 'the start' those of when the effect began (qword_143C51C90). 0x020: viewing angle = key, direction and roll = now + key; 0x040: all three = key, the direction by the shorter way from now; 0x060: viewing angle = start + key, direction and roll = now + key; 0x0C0: all now + key, with no limit to one turn; 0x100: all start + key, the direction by the shorter way.
- V: 0x000, 0x140 and 0x1C0 take the angles now, let EffectCamera_TurnForTile choose the direction for a tile, then add the key: 0x000 the tile of the target of this run (the second argument; always the first target in the main timeline), 0x140 the caster's, 0x1C0 the tile aimed at (EffectRequest tile_x, tile_layer, tile_y). No mode points the camera at a unit (corrected 2027-01-02).
- V (run outside the game): only 0x000 brings the chosen angles into 0..4095 before it adds the key, so where the chosen direction crosses 0 the camera goes the long way round: from 0xE00 to the next corner it runs back over 0xA00 and 0x600 to 0x200; 0x140 and 0x1C0 go on to 0x1200, a quarter turn.
- V: every other value (0x080, 0x0A0, 0x0E0, 0x120, 0x160, 0x180, 0x1A0, 0x1E0) changes nothing, and the channel stays free.
- V: otherwise the end goes to qword_143C51C80, the movement (mask & 0x1E00) to dword_143C51C6C, the frames to dword_143C51C70 and 0 to the frame counter dword_143C51C74; EffectCamera_Step carries it out.

## State touched

- Calls: [SceneUnit_GetTile](SceneUnit_GetTile.md), [EffectCamera_TurnForTile](EffectCamera_TurnForTile.md)

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md), [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md)

## Notes

Name is ours (was sub_140381C08).

## Open questions

None recorded.
