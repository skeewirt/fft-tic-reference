# SceneEnd_Apply

- **Address:** `0x14020DAEC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SceneEnd_Apply(int answer, char in_battle)`
- **Callers:** sub_14020DC78, sub_14020E174
- **Callees:** sub_1402735C0, Battle_EndWithResult, UIState_BeginTransition, Battle_CommandTask, TileOverlay_Rebuild, Guide_TryAutoShow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Acts on the answer of EventScript_SkipTick when a scene's scripts have ended: starts what follows the event.

## Behavior

- V: answer 9: result 1 and battle state 94 (through Battle_EndWithResult), and the fade out. Answer 10: state 59 with the result dword_140D3A848 = 0. Answer 11: state 85. Answer 12: state 59, result 4. Answer 19: state 59, result 3 (the ending). Any other answer does nothing.
- V: answer 0 with the second argument set runs Battle_CommandTask at once; with it 0 it first calls sub_1402735C0, sets dword_140D3A864 to 1, runs Battle_CommandTask and, for the loaded events 5 and 19, shows guides 200 and 221.
- V: a second argument that is not 0 leaves out sub_1402735C0 for answers 9 and 10.

## State touched

- Calls: [Battle_EndWithResult](Battle_EndWithResult.md), [UIState_BeginTransition](UIState_BeginTransition.md), [Battle_CommandTask](Battle_CommandTask.md), [TileOverlay_Rebuild](TileOverlay_Rebuild.md), [Guide_TryAutoShow](Guide_TryAutoShow.md)

## Open questions

None recorded.
