# AWrittenBufferIsCopiedWholeEveryFrame

- **Kind:** observed behaviour
- **Scope:** engine (graphics memory)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [UploadBuffers_BeginRound](../functions/UploadBuffers_BeginRound.md), [UploadBuffers_CopyWord](../functions/UploadBuffers_CopyWord.md), [DrawList_Submit](../functions/DrawList_Submit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A buffer the game writes to on every frame (usage 2) lies twice in upload memory and twice on the card. Its whole half is copied on each frame, however little of it was written.

## Behavior

- V: the half in use is the lowest bit of the frame number 0x140C6AD40, which counts 0 to 5 and starts again (0x140088579).
- V: the copies are made in two rounds. The first (byte +0x10A0F = 1) starts as soon as the frame number has moved on, before anything of the frame is drawn. The second (= 2, in sub_140087ECC, which App_RunFrame calls at the frame's end) takes only entries that were not to be copied in the first and are in use now, such as a buffer made in between; without any the byte becomes 3.
- V: so a buffer costs its size once a frame from the moment it exists till it is given back. The room of a draw list (320 bytes a record) is such a buffer: its cost follows the records it has room for, not the records drawn.
- V: buffers of usage 1, 4 and 6 are copied only when something new was written into them (byte +148 and the pointer +152; sub_14005DDFC for 1 and 6, sub_14005DF84 for 4).

## Open questions

None recorded.
