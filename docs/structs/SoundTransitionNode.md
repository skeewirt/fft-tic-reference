# SoundTransitionNode

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 48 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One node of the sound manager's music transition list (the manager object plus 0x530): a queued background-music transition with its two countdowns' first half and the music state to restore.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="next"></a>`0x0` | next | `pointer` | V | List link (next node). |
| <a id="prev"></a>`0x8` | prev | `pointer` | V | List link (previous node). |
| <a id="transition_id"></a>`0x10` | transition_id | `int32` | V | The BGMTransition row id the node was queued for; SoundManager_StartOrCancelTransition acts only on a node whose id equals its argument. |
| <a id="hold_seconds"></a>`0x14` | hold_seconds | `float` | V | The BGMTransition column hold_seconds (row +0x0C), counted down by SoundManager_Update while the armed byte is set; at zero music slot 1 is loaded with sound id 127. |
| <a id="armed"></a>`0x18` | armed | `uint8` | V | 1 when the sound entry the row names exists and hold_seconds is counting; cleared when it runs out. |
| <a id="saved_slot"></a>`0x20` | saved_slot | `int32` | V | The music slot that was current when the node was queued (dword_1418623A0); copied to the manager's +0x558. |
| <a id="saved_sound_id"></a>`0x24` | saved_sound_id | `int32` | V | The sound id that was current (dword_1418623B8); copied to the manager's +0x55C. |
| <a id="track_id_1"></a>`0x28` | track_id_1 | `int32` | V | The first of two track ids held by qword_142E7FB0C; bound to music slot 1 when the transition starts in mode 1. |
| <a id="track_id_2"></a>`0x2C` | track_id_2 | `int32` | V | The second track id; bound to music slot 2. |

## Behavior

- V: the node is allocated by sub_1401D9174 and freed by SoundManager_StartOrCancelTransition; only those two functions and SoundManager_Update touch the list.

## Referenced by

- Observed behaviours: [MusicTransitionRowsAreTwoSecondsCountdowns](../behaviors/MusicTransitionRowsAreTwoSecondsCountdowns.md)

## Notes

Detail: the sheets sub_1401D9174, SoundManager_StartOrCancelTransition and SoundManager_Update. Bytes +0x19..+0x1F are not read.

## Open questions

None recorded.
