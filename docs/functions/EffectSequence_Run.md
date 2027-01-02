# EffectSequence_Run

- **Address:** `0x14031A3DC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectSequence_Run(void)`
- **Callers:** the battle frame loop
- **Callees:** Effect_RunStateMachine, the sequence kind handlers, EffectCamera_Step

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per frame driver of the effect sequence entries: runs the handler of every active entry and retires finished ones.

## Behavior

- V: runs the effect state machine first, then walks the linked list of active sequence entries (96 bytes each, at most 17 per frame).
- V: the handler comes from the effect sequence handler table (0x140682F30) by the kind byte at +3 of the entry (the bound is the byte compare at 0x14031A51C); a non-zero result keeps the entry. An entry whose kind is above 22 is retired without a call and ends that call's walk (the entries after it wait for the next call). The table's only reader is the lea at 0x14031A52D.
- V: the handlers get no argument (rcx holds the table's address) and read the entry from qword_14186D768; EffectSequence_HoldTwoFrames and EffectSequence_SpawnGroup16 (the two read for this) advance their state on every call and test neither the pause flag nor the step flags.
- V: a zero result retires the entry: frees an attached object, unlinks it from the active list and appends it to the free list.
- V: last it calls EffectCamera_Step, unless the game is paused or the frame is only drawn (stepping flag 2).
- V: it also sets the stepping flags (1 or 2) from the frame counter against a frame skip count, and returns whether any entry or the state machine still runs.

## State touched

- Calls: [Effect_RunStateMachine](Effect_RunStateMachine.md), [EffectCamera_Step](EffectCamera_Step.md)

## Referenced by

- Resolves registries: [EffectSequenceHandlers](../registries/EffectSequenceHandlers.md), [EffectSequenceKinds](../registries/EffectSequenceKinds.md)

## Notes

Name is ours.

## Open questions

?: what frame skip counts 0, 1 and 2 correspond to in play.
