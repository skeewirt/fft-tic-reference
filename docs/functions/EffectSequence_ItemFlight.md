# EffectSequence_ItemFlight

- **Address:** `0x140315B10`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectSequence_ItemFlight(void)`
- **Callers:** EffectSequence_Run (tbl_EffectSequenceHandlers slot 20)
- **Callees:** Fixed_Sqrt, sub_1402F3A04, ResourcePool_AllocBlocks, Item_GetRecord, ItemIcon_Set, EffectObject_Alloc, EffectObject_Free, sub_140310CE4, sub_140311CB0, SceneObject_FindBySlot, sub_1401FAEE8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sequence kind 20 handler: flies an item from a start point to an end point in a straight line, drawn as the item's icon or as a model, then ends the entry.

## Behavior

- V: the entry is qword_14186D768 (state at +8, effect kind word at +4, item id at +40). State 1 stores the start-to-end vector (words at word_14186D778..784), its length (Fixed_Sqrt) and a speed of 0x8000, copies the step count (dword_14186D770) into word_1437A5BF8, frees a buffer held at +88 (sub_1402F3A04) and sets state 2.
- V: state 1 then reads the low byte of the effect kind's word in tbl_EffectKindRecords (4 bytes per effect kind, read as the word at 0x140682FF2) for the entry's effect kind: 0 allocates a 0x1910-byte buffer at +88 (2 blocks of 4 records of 80 bytes and 13 of 104), 1 a 0x780-byte buffer (2 blocks of 12 records of 80 bytes); -1 uses the item: equipment category 32 (Item_GetRecord byte +5) allocates a 0xA00-byte buffer (2 blocks of 16 records), any other item gets its icon (ItemIcon_Set) put into a new effect object (EffectObject_Alloc, index kept at +52).
- V: state 2 moves the point along the vector by the speed each frame, takes the heading and pitch from atan2 of the remaining vector (4096 per turn) and draws with sub_140310CE4 (the model) or sub_140311CB0 (the item icon, for a -1 kind whose item is not category 32).
- V: when the count reaches 2, unless dword_1437A5C10 is -1, the item's category is 33 or 34, or entry +44 is 0, it looks up the scene objects of the unit slots at +20 and +32 and calls sub_1401FAEE8 (as EffectSequence_ProjectileFlight does); the count goes down by one a frame.
- V: at 0 it frees the effect object, updates dword_1418732C8 (1 -> 0 after the same call, or 1 -> 2 when the entry has no +28 word and its sub-kind +33 is not 3 or 4) and sets state 3; states 1 and 2 return 1, any other 0.
- I: an item thrown at a unit (the Throw command): the entry carries an item id, a -1 kind draws that item's own icon, and the flight is a straight line rather than the ground-following projectile of kind 1.
- V: the speed 0x8000 is 8 scene units a step, a step each game step (60 a second); seen live 2026-12-31 with a crossbow, Throw Stone and a thrown knife. Categories 32, 33 and 34 are the throwing stars, the bombs and the chemist's items: a star is drawn as model 3 of tbl_EffectModels, the others by their icon. Behavior: ThrownAndShotThingsFly.
- V: compares the low byte of the effect kind's parameter word with 0 and 1 and the whole word with -1 (0xFFFF = none); the word is read at 0x140315F13 (the other readers are 0x140313656, 0x140314809, 0x140315860 and 0x140315C71), all through an image-relative displacement.
- V: state 1 prepares the item's drawing record (0x14186D838 + 488 per effect object) and copies it for the second buffer (+136): page 30 at +30, the picture's corners (16 x 16 texels) at +20, +28, +36 and +44, its colours at +22, the header at +10, -1 at +56, the rest 0.

## State touched

- Calls: [Fixed_Sqrt](Fixed_Sqrt.md), [ResourcePool_AllocBlocks](ResourcePool_AllocBlocks.md), [Item_GetRecord](Item_GetRecord.md), [ItemIcon_Set](ItemIcon_Set.md), [EffectObject_Alloc](EffectObject_Alloc.md), [EffectObject_Free](EffectObject_Free.md), [sub_140311CB0](sub_140311CB0.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Observed behaviours: [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Notes

Name is ours (was sub_140315B10). The other 22 slots: 0, 7, 10, 11, 14 and 16 are an empty function; the rest are the named EffectSequence_* / EffectFlash_Start / EffectPalette_Step handlers.

## Open questions

? which effect kinds use slot 20 (stock rows 3, 6 and 16 of tbl_EffectKindRecords name it; EffectSequence_AddProjectile and EffectSequence_AddWeaponHit write such entries); ? what equipment categories 32, 33 and 34 are.
