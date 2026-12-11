# MapUITextures_Load

- **Address:** `0x1400CAF20`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void MapUITextures_Load(void *manager)`
- **Callers:** not recorded
- **Callees:** NxdRegistry_Find, TextureObj_Commit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the map's user-interface texture slots (1..19) from RefinedBgUITexture and RefinedBgUITextureFrames rows and fills the per-slot animation arrays.

## Behavior

- V: for slots 1..19 fetches the RefinedBgUITexture row (table 223, cached in qword_143CD9FC8) by index and reads the word +0xC into manager +4*slot+1760 as 1.0 / value (0x1400CAFC8), the word +0xE into manager +4*slot+1680 (0x1400CB000), the byte +0x10 into manager +slot+1840 (0x1400CB023) and the byte +0x11 into manager +slot+1860 (0x1400CB045); the +4 list (count at +8) gives the frame set ids.
- V: for each of the two frame slots it fetches table 222 rows (v51, 0 .. count-1) and builds a TextureObj from the row's +8 path (0x1400CB077); when both flag bytes are non-zero and the frame count is above 1, only frame 0 is loaded (0x1400CB11F, 0x1400CB14F).
- V: CharaRenderer_Update (0x1400D4D99..0x1400D4DE2) loads manager +4*slot+1680 as the wrap count (0x1400D4D9E) and adds delta x manager[4*slot+1760] to the float timer at +1600 (0x1400D4DA6, 0x1400D4DBE); the delta is 1.0 from GameTasks_RunFrameSteps (0x14025769D).
- V: table 222 has exactly 17 rows (one per first key, second key 0), so each texture has one usable frame in the stock data; the frame pin flags are set on every row except row 0.
- ?: why two separate flag bytes are both required, and why +0xC and +0xE are still filled when the animation is pinned.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [TextureObj_Commit](TextureObj_Commit.md)
- Writes: [MapUiTextureSlotArrays.frame_count](../structs/MapUiTextureSlotArrays.md#frame_count), [MapUiTextureSlotArrays.speed](../structs/MapUiTextureSlotArrays.md#speed), [MapUiTextureSlotArrays.pin_flag_a](../structs/MapUiTextureSlotArrays.md#pin_flag_a), [MapUiTextureSlotArrays.pin_flag_b](../structs/MapUiTextureSlotArrays.md#pin_flag_b)

## Open questions

None recorded.
