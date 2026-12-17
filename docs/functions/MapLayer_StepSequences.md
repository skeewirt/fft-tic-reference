# MapLayer_StepSequences

- **Address:** `0x14024E88C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long MapLayer_StepSequences(void)`
- **Callers:** SceneColourPair_WriteVertexColours
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the battle map's layers 1 to 8 (windmills, gates, bells) one step on in the motion each one runs.

## Behavior

- V: a layer whose dword at 0x140DDEFD0 + 4 x layer is not 0 is moving. Its counter grows by the high four bits of its record's byte at 0x14114B1D4 + 168 x layer (16 = one a frame), and not at all while g_PauseManager + 24 has bit 4.
- V: past the step's time the next step begins; when that one's time is 0 the layer's dword becomes 0 and it stays where it is.
- V: a motion that has no steps cannot be started: EventWork_RunCommand's command 128 sets the counter to 2 and the step's time to 0, nothing loads a time, and the divide at 0x14024ECC0 ends the game (seen live 2026-12-16, effect 454 on a map whose pieces have no motion 1). I: the game's own scripts and effects never do that on its maps.
- V: at the start of a step the change of each of the nine numbers is worked out from where the layer is (the pose's way 1: to the number, 2: by it), then each frame the share of the change that its way asks for is added (4 evenly, 8 by a sine, 16 by 1 + a sine). Behaviour MapLayerMotions has the data.

## Referenced by

- Observed behaviours: [MapLayerMotions](../behaviors/MapLayerMotions.md)

## Open questions

None recorded.
