# EffectObject_BuildFrameQuad

- **Address:** `0x140380FB8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char EffectObject_BuildFrameQuad(void *object, unsigned short slot)`
- **Callers:** EffectObject_Step
- **Callees:** sub_1400D2FA4, Math_RotateTranslateVector, sub_1400D372C, Mem_CopyChecked, sub_140274C6C, sub_140274C10, EffectNxd_SpriteKindB

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the textured quad of an effect object's current frame: the frame's texture rectangle and four corners from tbl_EffectObjectFramePack, rotated and placed at the object, and queues it for drawing.

## Behavior

- V: the object's position is the three ints +440 / +444 / +448 (>> 12); its depth after the view transform (Math_RotateTranslateVector) picks the draw bucket, (depth >> 2) - 8 clamped to 4..383.
- V: in the free-camera mode (dword_142E7FC98 set and unk_142E7FAFC = 1) it builds a full 3D quad (sub_1400D372C with the angle +418) and forces bucket 4; otherwise it builds a screen-facing rotation from the angle +418 (cosine / sine tables) and the third camera vector (renderer +147660 / +147664).
- V: the frame's record: the word at pack +4 gives the index's offset, the index word for frame +411 gives the record's offset (both from pack +4). The 136-byte draw record n + 1 of the object takes the colour bytes +408..+410, the record's u, v, width and height as the four corner UVs (u, v), (u + width, v), (u, v + height), (u + width, v + height), its four corner points (transformed by sub_140274C6C / sub_140274C10, or by the 3D path), word +30 = (flags & 0xE0) | 8, byte +15 = 0x2C | (flags byte 1 & 2), word +22 = object +412.
- V: unless renderer byte +148509 is set it links the record into the bucket list (qword_14186B048) and calls EffectNxd_SpriteKindB(record, -1, 0), with two more 64-byte list nodes per object.
- V (live, the census): its pack reads counted 3,630 during one summon (2026-12-05).

## State touched

- Calls: [Math_RotateTranslateVector](Math_RotateTranslateVector.md), [Mem_CopyChecked](Mem_CopyChecked.md), [EffectNxd_SpriteKindB](EffectNxd_SpriteKindB.md)

## Referenced by

- Observed behaviours: [EffectSpritesTakeElementPalettes](../behaviors/EffectSpritesTakeElementPalettes.md), [PermanentVfxDrawFlags](../behaviors/PermanentVfxDrawFlags.md)
- Reads tables: [EffectObjectFramePack](../tables/EffectObjectFramePack.md)

## Notes

Name is ours (was sub_140380FB8). In-place table: exe.effect.object_frames.

## Open questions

? what renderer byte +148509 turns off.
