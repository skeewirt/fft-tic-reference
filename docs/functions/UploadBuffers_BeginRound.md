# UploadBuffers_BeginRound

- **Address:** `0x14004F414`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void UploadBuffers_BeginRound(UploadBufferManager *m)`
- **Callers:** sub_14008D9A0 (0x14008DB24), sub_140087ECC (0x14008810D, only when the first round has not been started)
- **Callees:** memmove

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the first of a frame's two rounds of buffer copies: notes which written buffers there are and hands the copying to the job threads.

## Behavior

- V: takes the half of the upload memory to copy from: the lowest bit of the frame number (0x140C6AD40), kept in bit 28 of the dword +0x10A6C beside the number of 64-buffer words.
- V: copies the bits of the entries that are free into the words this frame works with (+0x10A60), under the manager's lock.
- V: sets the round (byte +0x10A0F) to 1, the next word to do (+0x10A38) to 0, and starts one job for each job thread.

## State touched

- Reads: [g_Application](../globals/g_Application.md)

## Referenced by

- Observed behaviours: [AWrittenBufferIsCopiedWholeEveryFrame](../behaviors/AWrittenBufferIsCopiedWholeEveryFrame.md)

## Notes

Name is ours; the class is faith::Graphics::Device_Platform::UploadBufferManager. sub_140088280 moves the frame number on (0 to 5, then 0 again) and calls sub_14008D9A0 with the next instruction but one. Source: exe code read 2026-12-26. 360 bytes, read whole.

## Open questions

None recorded.
