# SceneLight_SetAmbient

- **Address:** `0x14024A068`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int *SceneLight_SetAmbient(long a1, int red, int green, int blue)`
- **Callers:** MapBlock_RunCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the running ambient colour of the scene.

## Behavior

- V: the three numbers (0 to 255, 128 = a picture's own colour) go to qword_14114B118, and times 16 to qword_1411A38A4.
- V: does nothing while byte_143CDA844 is 1.
- V: MapBlock_RunCommand's command 50 hands it the three bytes of the light record read with a sign (0x140251143): 128 and more come out below 0 and take that colour away (seen live 2026-12-16: a blue of 140 left a map yellow). The stock records hold 127 at most at that point; map 127's 128 is given by the code itself.

## Open questions

None recorded.
