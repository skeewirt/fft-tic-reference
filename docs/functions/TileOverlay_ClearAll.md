# TileOverlay_ClearAll

- **Address:** `0x1400D9EB8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TileOverlay_ClearAll(void *overlay)`
- **Callers:** Battle_TimelineFocusCamera, Deployment_Finish, Deployment_Start, TileOverlay_Rebuild, sub_140255D8C
- **Callees:** TileOverlay_SetMarkBit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears the first mark dword of every tile of the tile overlay and forgets the cursor's tile.

## Behavior

- V: walks the 512 entries from overlay + 0x18 to + 0x1818 (12 bytes each) and writes 0 to the first dword of each.
- V: sets the changed byte (+0x182C) to 1; when the cursor's tile (+0x181C) is 0 or more, clears its bit 0 through TileOverlay_SetMarkBit and sets it to -1.
- V: sub_140255D8C calls it on the UI manager's panel (manager + 0x170) after MapMesh_ResetFaceLight.

## State touched

- Calls: [TileOverlay_SetMarkBit](TileOverlay_SetMarkBit.md)

## Referenced by

- Observed behaviours: [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
