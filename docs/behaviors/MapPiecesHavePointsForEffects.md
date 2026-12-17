# MapPiecesHavePointsForEffects

- **Kind:** observed behaviour
- **Scope:** engine (battle maps with moving pieces)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapResourceFile](../formats/MapResourceFile.md), [SceneColourPair_WriteVertexColours](../functions/SceneColourPair_WriteVertexColours.md), [EffectCb_EventPointEmitters](../functions/EffectCb_EventPointEmitters.md), [EffectCb_EventPointEmitters3](../functions/EffectCb_EventPointEmitters3.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A moving piece of a battle map can have four points that turn and move with it; two effects shoot their particles from them.

## Behavior

- V: the points are the places (words 4 to 6) of the last 32 of the 128 poses in the map's motion data, four for each of the pieces 1 to 8 in turn, counted from where the piece is. No motion of maps 53, 55 and 83 uses those poses.
- V: they are worked out only while effect 454 or 464 runs and only on maps 53, 55 and 83, by the map's number.
- V (data): map 53 has points at its pieces 1 to 5, map 55 at 3 to 5, map 83 only zeros (the pieces' own middles).
- V: both effects start motion 1 of the pieces 1 to 6 when they begin. A piece without a motion 1 then ends the game (MapLayer_StepSequences).
- V: corrected 2026-12-16: this page named effects 370 and 380, the files' places counted wrongly. An effect's file is the one g_EffectFileTableA gives its number.

## Open questions

None recorded.
