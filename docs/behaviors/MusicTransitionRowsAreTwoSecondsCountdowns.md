# MusicTransitionRowsAreTwoSecondsCountdowns

- **Kind:** observed behaviour
- **Scope:** engine (background music transitions)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [sub_1401D9174](../functions/sub_1401D9174.md), [SoundManager_StartOrCancelTransition](../functions/SoundManager_StartOrCancelTransition.md), [SoundManager_Update](../functions/SoundManager_Update.md), [MusicSlot_FetchRecord](../functions/MusicSlot_FetchRecord.md), [SoundTransitionNode](../structs/SoundTransitionNode.md), [SoundManagerMusicInsert](../structs/SoundManagerMusicInsert.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A BGMTransition row gives two durations in seconds: how long the queued transition holds before music slot 1 is replaced by sound id 127, and how long a temporary music insert plays before the earlier music is restored.

## Behavior

- V: column hold_seconds (row +0x0C) is copied to the queued node (+0x14) when the transition is queued and the sound entry the row names exists; SoundManager_Update decreases it each frame and, at zero, loads sound id 127 into music slot 1 and clears the node's armed byte.
- V: column restore_seconds (row +0x10) is copied to the sound manager (+0x548) when the transition is started in mode 1; SoundManager_Update decreases it and, at zero, restores the music slot and sound id saved in the node.
- V: both are advanced by (step count x step size) / 300000.0 per frame, the same expression the UI fade and pause timers use, so they are in the game's own seconds.
- V: only the oldest queued node is looked at, by both functions.

## Open questions

? what sound id 127 stands for (no name in the executable).
