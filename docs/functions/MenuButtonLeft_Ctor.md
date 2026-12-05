# MenuButtonLeft_Ctor

- **Address:** `0x1402AB6F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `UIGadgetFFTOMenuButtonLeft *MenuButtonLeft_Ctor(UIGadgetFFTOMenuButtonLeft *g)`
- **Callers:** sub_140121680, FacilityTop_Ctor
- **Callees:** UIGadgetFFTORadioButtonMenu_Ctor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of the left menu button gadget (UIGadgetFFTOMenuButtonLeft).

## Behavior

- V: runs the base constructor, sets the vtables 0x1407169C8 (+0) and 0x140716978 (+16), constructs the radio button menu at +24 (UIGadgetFFTORadioButtonMenu_Ctor).
- V: clears the column node (+320) and the three 24-byte button slots from +328; row key +400 = -1, cursor +404 = 0, button count +408 = 1.

## State touched

- Calls: [UIGadgetFFTORadioButtonMenu_Ctor](UIGadgetFFTORadioButtonMenu_Ctor.md)
- Writes: [UIGadgetFFTOMenuButtonLeft](../structs/UIGadgetFFTOMenuButtonLeft.md)

## Referenced by

- Called by: [FacilityTop_Ctor](FacilityTop_Ctor.md)

## Notes

The base constructor is shown under a runtime-library name in the database; it is not that function.

## Open questions

None recorded.
