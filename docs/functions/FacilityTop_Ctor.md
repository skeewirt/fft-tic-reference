# FacilityTop_Ctor

- **Address:** `0x1402AC438`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `UIFFTOFacilityTopBase *FacilityTop_Ctor(UIFFTOFacilityTopBase *top)`
- **Callers:** sub_140197898, sub_14019D0E8, sub_1401CADA0, sub_1401CAE54
- **Callees:** sub_14028F46C, MenuButtonLeft_Ctor, sub_1402AC00C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of the facility top menu base (UIFFTOFacilityTopBase), used by the town facility top screens.

## Behavior

- V: vtable 0x140716890; a text area at +8 (vtable UIGadgetFFTOTextArea 0x140716D38, constructed by sub_14028F46C); +112 = 0; the left menu button gadget at +120 (MenuButtonLeft_Ctor); the tab gadget at +536 (sub_1402AC00C); +608, +616, +624 = 0 and byte +632 = 0.

## State touched

- Calls: [MenuButtonLeft_Ctor](MenuButtonLeft_Ctor.md)
- Writes: [UIFFTOFacilityTopBase](../structs/UIFFTOFacilityTopBase.md)

## Open questions

None recorded.
