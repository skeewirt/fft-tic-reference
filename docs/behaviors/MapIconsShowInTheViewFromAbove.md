# MapIconsShowInTheViewFromAbove

- **Kind:** observed behaviour
- **Scope:** engine (battle maps, the tactical view)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [NxdDataRefinedBgMeshNodeRow](../structs/NxdDataRefinedBgMeshNodeRow.md), [MapMesh_NodeMode](../functions/MapMesh_NodeMode.md), [MapMeshNodeFadeModes](../registries/MapMeshNodeFadeModes.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Trees, fires and other tall things of a battle map have an icon, a part of its own that is drawn only in the tactical view, straight from above; the thing itself is not drawn there.

## Behavior

- V (data): on all 22 maps with parts named icon_X the rows follow one rule: an icon starts hidden with fade_mode 2 when it lies flat, and 3 with clamp_texture 1 when it stands upright; every part whose name starts with the X of an icon has fade_mode 1; all other parts have 0.
- V (seen live 2026-12-16): in the tactical view the parts of fade_mode 2 and 3 are drawn and those of 1 are not, and back in the other views. An upright icon (3) turns to the camera about the middle of its part.

## Open questions

None recorded.
