# EventBalloon_FaceOfUnit

- **Address:** `0x140221798`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int32_t EventBalloon_FaceOfUnit(int32_t face, uint32_t unit, int32_t *colour)`
- **Callers:** EventBalloon_MeasureWidth
- **Callees:** sub_14022AA88

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The face number and colour an event balloon shows beside its text.

## Behavior

- V: with a face asked for (not -1; the dword at +64 of the balloon's request) a number below 10 is an entry of the battle's event faces (0x1437A1348), and with the dword at 0x142FF9EAC set the single face at 0x1437A1398 stands in for every one. The colour is 8 + byte +4 of the unit's record, at most the face's own colour count.
- V: with -1 the face is the speaking unit's: sub_14022AA88 gives its place in the look pool and the colour, and g_LookPoolFaceValue the face; for the unit being shown apart (record byte +401 equal to the byte at 0x140C6AD76) the face comes from its sprite shape through g_SpriteIdToShape (0..159) or a fixed list of shapes from 176 on. The same steps as sub_140214134, the face of the turn list and the status panels.
- V: EventBalloon_MeasureWidth, its one caller, stores the face at +36 and the colour at +40 of the balloon.
- V: with the answer -1 the place of the portrait stays empty (seen live 2026-12-28: the call answered -1 for a balloon with a speaker, a gap and no picture).

## State touched

- Calls: [sub_14022AA88](sub_14022AA88.md)

## Referenced by

- Called by: [EventBalloon_MeasureWidth](EventBalloon_MeasureWidth.md)

## Notes

Name is ours.

## Open questions

None recorded.
