# ScriptedActorPresets

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x14068B800`
- **Rows:** 6 rows of 8 bytes
- **Keyed by:** record 0..5, then a null pointer
- **Read by:** [MapMesh_ApplyCornerPatches](../functions/MapMesh_ApplyCornerPatches.md)
- **Row layout:** [ScriptedActorPresetsRow](../structs/ScriptedActorPresetsRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Corner weld list of battle map 50: a null-terminated list of 6 record pointers; each record welds a map quad corner to a map triangle vertex (not unit presets). Verdict: designer-data.

## Behavior

- V: the loop ends at the null pointer after 6 entries; sibling lists exist for battle maps 22, 27, 30 and 47
- V: MapMesh_ApplyCornerPatches (0x140348038): reads the list of the loaded battle map (g_CurrentMapId); this list (0x14068B800) is chosen for map id 50; maps 47, 27, 30 and 22 use sibling lists at 0x14068B7A0 / 0x14068B850 / 0x14068B8A0 / 0x14068B920 and any other map an empty default list
- V: the records are quad index, corner, triangle index, vertex (struct MapCornerPatchRecord), not unit presets

## Notes

Our names. Tags: V reader, ? meaning.

## Open questions

- ?: how the welds show on map 50
