# ShopVoiceLineHasVoiceFlag

- **Kind:** observed behaviour
- **Scope:** engine (shop keeper lines)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [ShopVoice_PickKey](../functions/ShopVoice_PickKey.md), [ShopVoice_Resolve](../functions/ShopVoice_Resolve.md), [EventMessage_ShowBalloon](../functions/EventMessage_ShowBalloon.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A shop keeper line is chosen from a ShopVoice set without repeating the last one, and the row's flag byte (column voiced) decides whether the line is voiced through the balloon code.

## Behavior

- V: ShopVoice_PickKey takes the rows of the key, drops the one whose +8 equals the key used last and picks one of the rest at random.
- V: ShopVoice_Resolve reads the byte +12 of the (key, 0) sub-row; its callers set the per-channel voice-pending byte g_CharaRenderMgr + 664 x channel + 12069 to 1 when it is non-zero; EventMessage_ShowBalloon plays the channel's voice only when that byte is non-zero (or no skip flag is set) and clears it after playing.
- M: the 11 non-zero stock rows hold the bit pattern of the float 1.0e-45, i.e. byte value 1; the code reads a byte although the layout calls the column a float.

## Open questions

None recorded.
