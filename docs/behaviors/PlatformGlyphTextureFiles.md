# PlatformGlyphTextureFiles

- **Kind:** observed behaviour
- **Scope:** engine (ui/platform/<platform>/texture and textureparts in 0008.pac)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [sub_1403DC8D0](../functions/sub_1403DC8D0.md), [GUIWidget_FindKeyIconImage](../functions/GUIWidget_FindKeyIconImage.md), [IconImage_AcquireById](../functions/IconImage_AcquireById.md), [NxdDataUIKeyDefine](../tables/NxdDataUIKeyDefine.md), [NxdDataUIKeyboardKeyIcon](../tables/NxdDataUIKeyboardKeyIcon.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 231 platform button-prompt textures and their part files: 63 console buttons across the Xbox, PS5 and Switch 2 folders, and 168 PC glyphs (166 keyboard key icons and 2 controller overviews). Each texture has a matching .utexpt part file.

## Behavior

- V (path list, 0008.pac): the platform folders are hermia = Xbox (config picture ui_img_controller_xbox), prospero = PS5 (ui_img_controller_ps5), ounce = Switch 2 Joy-Con (ui_img_controller_switch2_joy_con) and win = PC (ui_img_controller_pc). Each has 21 .tex and 21 .utexpt files except win with 168 .tex and 168 .utexpt files; 231 textures in all.
- V: each console folder holds the same 19 button textures ui_button_<name>_uitx.tex (.utexpt): dpad, lstick, ld, ll, lr, lu, rd, rl, rr, ru, l1, l2, l3, r1, r2, r3, rstick, select and start, plus the two controller overview pictures (normal and classic).
- V: the win folder holds ui_img_controller_pc (normal and classic) and 166 key icons key_001..key_166_uitx.tex (.utexpt). sub_1403DC8D0 builds the path 'ui/platform/win/textureparts/key_%03d_uitx' (with the UITextureParts scheme) for a key number; GUIWidget_FindKeyIconImage maps icon ids 1100..1265 to key number = icon_id - 1099 by reversing UIKeyboardKeyIcon rows 1..166 (row k has icon_id 1099 + k).
- V: the key numbers are assigned by UIKeyDefine (table 35). Its row key is the Windows virtual-key code; the four dwords at +0x0C, +0x10, +0x14 and +0x18 are UIKeyboardKeyIcon row keys for the default layout and layout kinds 2, 3 and 4. For the default column 0x31..0x39 ('1'..'9') give key_001..key_009, 0x30 ('0') gives key_010 and 0x41..0x5A ('A'..'Z') give key_011..key_036; the remaining key numbers cover the other keys of the keyboard.
- V: IconImage_AcquireById routes icon ids 1100..1265 to GUIWidget_FindKeyIconImage, so a keyboard prompt glyph is the key_<row key> texture of the row UIKeyDefine names for the active layout kind.

## Notes

The four layout kind columns of UIKeyDefine: +0x0C is the default layout; +0x10, +0x14 and +0x18 are the layout kinds 2, 3 and 4 (the same kind numbering as NxdDataUIKeyDefineRow). The full 166-key number-to-key-name list is derived from UIKeyDefine rather than copied here.

## Open questions

? which physical keyboard layout each layout kind (default, 2, 3, 4) is; ? which controller each platform folder's graphics come from beyond the config picture name (hermia = Xbox and prospero = PS5 are named by the config string).
