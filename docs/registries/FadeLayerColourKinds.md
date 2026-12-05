# FadeLayerColourKinds

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [FadeLayer_GetColours](../functions/FadeLayer_GetColours.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The fade kinds FadeLayer_GetColours knows, with the start and end colour each gives.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="clearblacktoblack"></a>0 | `ClearBlackToBlack` |  | V | Transparent black to black. |
| <a id="clearwhitetowhite"></a>1 | `ClearWhiteToWhite` |  | V | Transparent white to white. |
| <a id="zerotohalfblack"></a>2 | `ZeroToHalfBlack` |  | V | 0 to 0x80000000. |
| <a id="whitetoblack"></a>3 | `WhiteToBlack` |  | V | White to black. |
| <a id="blacktowhite"></a>4 | `BlackToWhite` |  | V | Black to white. |
| <a id="layercolourfromclear"></a>6 | `LayerColourFromClear` |  | V | The layer's own colour with alpha 0 to alpha 255. |

## Notes

Kinds 5 and 7 and above write nothing.

## Open questions

None recorded.
