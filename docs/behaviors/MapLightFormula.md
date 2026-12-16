# MapLightFormula

- **Kind:** observed behaviour
- **Scope:** engine (battle map and unit shaders, map variation)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [DrawList_Submit](../functions/DrawList_Submit.md), [MapRenderer_ApplyVariationEffects](../functions/MapRenderer_ApplyVariationEffects.md), [MapRenderer_ApplyMapRow](../functions/MapRenderer_ApplyMapRow.md), [MapBlock_RunCommand](../functions/MapBlock_RunCommand.md), [MapVariationStruct](../structs/MapVariationStruct.md), [MapResourceFile](../formats/MapResourceFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the light of a battle map comes to the screen: the lighting picture, the scene's ambient and directional light on the map, the unit light pictures, and the colour settings of the map's variation over everything.

## Behavior

- V (shader): map = min(1, 2 x colour picture x lighting picture). With the variation's scene light switch on (member +0x45, m_LightColorEnabled) that is multiplied by 2 x corner light + ambient / 128, kept within 0 and 2.
- V (shader): unit = min(1, 2 x sprite x light), the light blended from two pictures of the map's system textures (lut_chara) by m_lutBlendFactor.
- V (tested live 2026-12-15, map 85, day, weather 0, variation 3): an ambient of 40, 60, 127 turned the whole map blue and left units and the background as they were.
- V (tested live): the directional light works in the Enhanced game: one light of colour 6000, 5000, 3000 from straight above lit every upward face and left the sides at the ambient; units did not change. The loader sets the three light colours to 0 and the ambient to 127, so no map shows it by itself.
- V (tested live): PostEffectLUT's three numbers tint the whole picture, units and background too (0.5 = unchanged). PostEffectDepthLUT's tint the near and the far part apart. PostEffectGlare's effect was slight at the values tried.
- V: the running values stand at g_CharaRenderer + 148512: depth lookup +4128 (8 floats, target +4192), colour lookup +4232 (3, target +4256), glare +3856 (4), the four row numbers +4320.

## Open questions

? how a unit's place and facing pick the spot on the light pictures; ? what each of the depth lookup's and the glare's numbers does; ? the directions' axes (only straight above was clear).
