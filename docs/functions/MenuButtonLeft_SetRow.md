# MenuButtonLeft_SetRow

- **Address:** `0x1402ABA80`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_SetRow(UIGadgetFFTOMenuButtonLeft *g, int key)`
- **Callers:** MenuButtonLeft_BindNodes, StatusScreen_SetSummary, sub_140123170
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the left menu button column from a UIMenuButtonLeft row.

## Behavior

- V: caches the key at +400; button count = min(the row's button_texts count, 3) -> +408; sets the column state 'Button02' / 'Button03' (+320).
- V: per button i below the count (slots of 24 bytes from +328: node, IconCheck node, help text dword): 'Icon' +248 = (char) icon_parts[i] (+0x18 list); 'Title' +248 = button_texts[i] (+0x8 list) when non-zero; slot +16 = help_texts[i] (+0x10 list).

## State touched

- Writes: [MenuButtonSlot](../structs/MenuButtonSlot.md)

## Referenced by

- Called by: [MenuButtonLeft_BindNodes](MenuButtonLeft_BindNodes.md), [StatusScreen_SetSummary](StatusScreen_SetSummary.md)

## Notes

Constructor MenuButtonLeft_Ctor (vtables 0x1407169C8 / 0x140716978); bind MenuButtonLeft_BindNodes ('Button01'..'Button03', 'IconCheck', node tag 11 with index i); input MenuButtonLeft_OnInput (confirm answers the cursor, back answers 100, a cursor change plays SeDefine 17); MenuButtonLeft_PlayBackSound plays SeDefine 15 (back); MenuButtonLeft_StepCursor steps the cursor; MenuButtonLeft_SetButtonEnabled enables or greys a button; MenuButtonLeft_SetFocus gives or takes the focus. Owners: UIFFTOFacilityTopBase (constructor FacilityTop_Ctor, the gadget at +120; FacilityTop_ShowHelpText shows slot[cursor]'s help text in the text area +8; FacilityTop_BindNodes binds) and the status screen (gadget at +0x18E8; StatusScreen_ShowButtonHelp shows screen +6720 + 24 x cursor). Structure: UIGadgetFFTOMenuButtonLeft.

## Open questions

None recorded.
