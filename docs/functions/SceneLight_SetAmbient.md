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

## Open questions

None recorded.
