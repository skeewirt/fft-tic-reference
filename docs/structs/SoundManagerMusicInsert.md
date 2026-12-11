# SoundManagerMusicInsert

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The sound manager fields that hold the music transition list and the single 'temporary music insert' countdown (offsets relative to g_SoundManager).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="transition_allocator"></a>`0x530` | transition_allocator | `pointer` | V | Allocator of the transition list (the list object starts here). |
| <a id="transition_sentinel"></a>`0x538` | transition_sentinel | `pointer` | V | Sentinel node of the list; the oldest node is its next node. |
| <a id="transition_count"></a>`0x540` | transition_count | `int64` | V | Number of queued nodes (set up by the constructor sub_1401D61B0). |
| <a id="restore_seconds"></a>`0x548` | restore_seconds | `float` | V | The BGMTransition column restore_seconds of the transition started in mode 1: counted down by SoundManager_Update; at zero the saved slot and id are restored. |
| <a id="restore_armed"></a>`0x550` | restore_armed | `uint8` | V | 1 while restore_seconds is counting; cleared by a new transition, by cancel and when it runs out. |
| <a id="saved_slot"></a>`0x558` | saved_slot | `int32` | V | Music slot to restore (copied from node +0x20). |
| <a id="saved_sound_id"></a>`0x55C` | saved_sound_id | `int32` | V | Sound id to restore (copied from node +0x24); MusicSlot_FetchRecord(slot, id) restores them. |

## Behavior

- V: the two countdown fields are durations in the game's own seconds: the same step expression advances the pause and UI fade timers.

## Referenced by

- Observed behaviours: [MusicTransitionRowsAreTwoSecondsCountdowns](../behaviors/MusicTransitionRowsAreTwoSecondsCountdowns.md)

## Notes

Partial: only the fields the transition functions touch.

## Open questions

None recorded.
