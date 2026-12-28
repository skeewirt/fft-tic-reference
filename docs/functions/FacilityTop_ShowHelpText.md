# FacilityTop_ShowHelpText

- **Address:** `0x1402AC824`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void FacilityTop_ShowHelpText(UIFFTOFacilityTopBase *top, int index)`
- **Callers:** sub_140198A90, sub_140198E78, sub_1401AD6F8, sub_1401B07EC, sub_1401B0A7C, sub_1402AC7E0
- **Callees:** sub_14028F754

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the help text of one left menu button in the facility top's text area.

## Behavior

- V: index below 0 does nothing; index 3 or more shows text 0; otherwise the text is the button slot's help text (+464 + 24 x index = the gadget at +120, slot +16).
- V: the text area at +8 gets the id (+104), its string is cleared and it is refreshed (sub_14028F754).

## State touched

- Reads: [UIFFTOFacilityTopBase](../structs/UIFFTOFacilityTopBase.md), [MenuButtonSlot](../structs/MenuButtonSlot.md)

## Referenced by

- Called by: [PoachersDen_TopMenuStep](PoachersDen_TopMenuStep.md), [PoachersDen_TopOnState](PoachersDen_TopOnState.md)

## Open questions

None recorded.
