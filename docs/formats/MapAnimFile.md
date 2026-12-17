# MapAnimFile

- **Kind:** file format
- **Extension:** `.bin`
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [MapAnim_Load](../functions/MapAnim_Load.md), [MapAnim_LookupStep](../functions/MapAnim_LookupStep.md), [MapAnim_Step](../functions/MapAnim_Step.md), [MapAnim_BuildBlends](../functions/MapAnim_BuildBlends.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The picture animations of a battle map (bg/anims/map_NNN_anim.bin): up to 32 animations of nine tracks of 900 steps. Which picture each one plays on is the RefinedBgAnim row's.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="tag"></a>+0 | tag | `char[8]` | V | FFTOANIM; +8 the map id. 32 bytes. |
| <a id="names"></a>+32 | names | `char[32][32]` | V | One name per animation, read by nothing: the picture is the RefinedBgAnim row's. |
| <a id="count"></a>+1056 | count | `u32` | V | Animations in use. |
| <a id="tracks"></a>+1072 | tracks | `32 x 9 x 3608` | V | Each track: 900 floats, the number of steps used, four more bytes. Track 0 = how far the picture moved over u, 1 = over v, 2 = the picture's number. 3 to 8 and the four more bytes are 0 in all 63 files. |

## Behavior

- V: the file is always 1,040,184 bytes.
- V: RefinedBgAnim's kind says how it plays: 1 pictures in a loop, 2 pictures once, 3 moving in a loop, 4 moving once, 5 both in a loop, 6 pictures fading into each other in a loop, 7 the same once. A row of kind 0 stops all of the map's animations from loading.
- V (seen live 2026-12-15): 60 steps a second; a track of 240 steps came round every 4 seconds.
- V: the kinds that play once stand on their first step until an event starts them.
- V (data): map 100 has a file and no row that plays it.

## Open questions

None recorded.
