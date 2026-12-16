# MapAnim_BuildBlends

- **Address:** `0x1400C7B88`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapAnim_BuildBlends(void *anim)`
- **Callers:** MapAnim_Load
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Works out, for the blended animation kinds, which picture each step fades to and how far.

## Behavior

- V: only kinds 6 (from the last picture back to the first) and 7 (no picture after the last).
- V: for every step of a track it stores the next different picture number, and the share (steps since this picture began) / (steps until the next one); the share is 0 when the picture lasts one step.

## Referenced by

- Reads file formats: [MapAnimFile](../formats/MapAnimFile.md)

## Open questions

None recorded.
