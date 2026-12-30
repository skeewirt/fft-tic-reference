# SoundManager_StartOrCancelTransition

- **Address:** `0x1401D7DDC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SoundManager_StartOrCancelTransition(void *transitionList, unsigned int transitionId, int mode)`
- **Callers:** Battle_InitScene, UILauncher_OnMenuAction, UILauncher_StartClassic, UILauncher_StartEnhanced, UILauncher_Update, UIAgentFFTOLauncher_vfunc_6, UISaveLoad_StateLoad, UISaveLoad_StateSourcePick and others (title and load screens)
- **Callees:** EventSlot_LoadTrack, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1402B1ED0, sub_1402B1E74

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the oldest queued music transition off the sound manager's transition list when it is the one named, and either starts its temporary music (mode 1) or just drops it (mode 2).

## Behavior

- V: the argument is the sound manager object plus 0x530 (the list: allocator +0, sentinel pointer +8, count +16). The oldest node is the sentinel's next node (0x1401D7E00); the function acts only when the list is not empty and the node's transition id (node +0x10) equals the argument.
- V: it clears the 'insert timer armed' byte of the sound manager (+0x550) first, then resets the music state (sub_1402B1ED0) and releases music slots 1 and 2 (sub_1402B1E74) in both modes.
- V: mode 1 with a node whose saved-slot dword (node +0x20) is non-zero: binds the node's two track ids (node +0x28 and +0x2C) to slots 1 and 2 (EventSlot_LoadTrack), looks the BGMTransition row (nxd 306) of the transition id up again, copies its dword +0x10 (column restore_seconds) to the sound manager +0x548 (0x1401D7EF0), sets +0x550 = 1 (0x1401D7EC8) and copies the node's 16 bytes from +0x20 on to the sound manager +0x558 (the music slot and sound id to restore later).
- V: mode 2 only releases the slots; it arms nothing.
- V: in both modes the node is then unlinked from the list, the count drops by one and the 48-byte node is freed through the list's allocator.

## State touched

- Calls: [EventSlot_LoadTrack](EventSlot_LoadTrack.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_SoundManager](../globals/g_SoundManager.md)
- Writes: [g_SoundManager](../globals/g_SoundManager.md)

## Referenced by

- Called by: [BattleJoinAddon_Show](BattleJoinAddon_Show.md), [UILauncher_Update](UILauncher_Update.md)
- Observed behaviours: [MusicTransitionRowsAreTwoSecondsCountdowns](../behaviors/MusicTransitionRowsAreTwoSecondsCountdowns.md)

## Notes

Name is ours. The restore timer it starts is counted down by SoundManager_Update; when it runs out that function restores the saved slot and sound id with MusicSlot_FetchRecord. Mode values other than 1 and 2 only clear the armed byte and free the node.

## Open questions

? the callers' meaning of the mode argument beyond 1 = start and 2 = cancel.
