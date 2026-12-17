# EffectCb_EventPointEmitters

- **Address:** `0x14035DDAC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectCb_EventPointEmitters(short ctx, int slot, int emitter, int frame)`
- **Callers:** EffectScript_OpSetCallback / EffectScript_OpCallCallback (through the callback table)
- **Callees:** EffectHeap_Free, EffectEmitter_Spawn, sub_14038DBDC, EventWork_RunCommand

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts motion 1 of a battle map's moving pieces 1 to 6 and every step of the effect spawns child effect emitters at points of the map's moving pieces, picked by each emitter record's type number (types 1-12 one point each, types 13 and 14 several).

## Behavior

- V: an effect callback (tbl_EffectCallbacks, 198 slots), attached to a live callback slot by effect script opcode 0x06 or called at once by 0x07; it runs as a small state machine on the context's per-slot state byte (+38 + slot): 1 = set up, 2 = every frame, 3 = end. Registry: EffectCallbacks.
- V (state 1): frees any old buffer, allocates 512 bytes with sub_14038DBDC, stores its pointer in the slot and in qword_140DE2B98, then runs EventWork_RunCommand(128, n, 1, 1) for n = 1..6, which starts motion 1 of the map's pieces 1 to 6; sets the state to 2.
- V: the buffer holds four points (x, y, z, 16 bytes each) for each of the map's eight pieces. SceneColourPair_WriteVertexColours fills it each frame while the buffer exists, on maps 53, 55 and 83 only: the points of the map's motion data (the places of its last 32 poses, behaviour MapPiecesHavePointsForEffects) turned and moved with their piece.
- V (state 2): unless paused (g_PauseManager+24 bit 8) or dword_1407B0758 bit 2 is set, loops over the 16 emitter records. For a record whose emitter word +96 is type 1..12 and age in [+188, +190) it takes one cell from the buffer: the grid index is a table (bytes at 0x14071F040) pair (column + 4 * row), 16 bytes per cell, three ints per cell (x, y, z, shifted left 12) and calls EffectEmitter_Spawn with the owner index and (script frame - record +188). Type 13 spawns at every cell of a 4-entry list (bytes 0x14071F041..0x14071F049) and type 14 at a 5-entry list (0x14071F049..0x14071F059).
- V (state 3): frees the buffer, clears the slot pointer and qword_140DE2B98, sets state 0.
- V: nothing; it only starts other emitters.

## State touched

- Calls: [EffectHeap_Free](EffectHeap_Free.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EventWork_RunCommand](EventWork_RunCommand.md)

## Referenced by

- Observed behaviours: [MapPiecesHavePointsForEffects](../behaviors/MapPiecesHavePointsForEffects.md)

## Notes

Read at purpose level (buffer sizes and record counts checked against the code). Name is ours (was sub_14035DDAC). Callback ids: 135; V (data): only effect 454 uses it (event effect 537, the story event 309). Seen live 2026-12-16 on a map with five moving pieces, one of them with points away from its middle: after a white flash, bursts and flying debris at the pieces, small sparks that follow them. 0x14035E3A8 is the shorter sibling with the same state 1 and 3 and a smaller state 2.

## Open questions

None recorded.
