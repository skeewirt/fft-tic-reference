# ClassicMenu_PushScreenWipe

- **Address:** `0x1402CC2E0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ClassicMenu_PushScreenWipe(int kind)`
- **Callers:** WorldEvent_StartFromResult, WorldMap_StartEventHere, WorldEncounter_StartBattle
- **Callees:** sub_1402CC130, sub_140158BEC, sub_1401523A0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Pushes the screen wipe (menu screen 35, ClassicMenu_ScreenWipeStep) onto the menu stack with its kind in the screen's record.

## Behavior

- V: when the map window object's dword +64 is non-zero it calls sub_1402CC130 first; otherwise it sets the world map agent's dword +228 to 8 (telling each of its children) and clears the fast-forward level while the fast-forward mode is 3 (the world map).
- V: pushes screen kind 35 (dword_140D4C948[depth] = 35, depth + 1) and stores kind in dword 8 of the new screen record (0x140D8D8E0 + 92 x depth; the records start 32 bytes before), then calls sub_1401523A0.
- V: the callers pass 0 for a random battle (WorldEncounter_StartBattle) and the second value of an opcode-25 settlement row for a story event (WorldEvent_StartFromResult, WorldMap_StartEventHere).
- V (census of the 63 stock opcode-25 rows, 2026-12-08): kind 1 on all 30 rows whose scene chain (the event and the events its chain rows start) reaches an event with a deployment area; kind 2 on the other 26, and on 7 rows whose chain reaches one too.

## Referenced by

- Called by: [WorldEncounter_StartBattle](WorldEncounter_StartBattle.md), [WorldEvent_StartFromResult](WorldEvent_StartFromResult.md), [WorldMap_StartEventHere](WorldMap_StartEventHere.md)

## Notes

Was sub_1402CC2E0.

## Open questions

None recorded.
