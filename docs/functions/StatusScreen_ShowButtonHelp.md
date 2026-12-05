# StatusScreen_ShowButtonHelp

- **Address:** `0x140126514`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_ShowButtonHelp(StatusScreen *screen, int index)`
- **Callers:** sub_140122CEC
- **Callees:** sub_14028F754

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the help text of the status screen's left menu button under the cursor and posts the matching screen event.

## Behavior

- V: index 0..2: the text is that button slot's help text (screen +6720 + 24 x index; 6720 = the gadget at +0x18E8 (6376, from MenuButtonLeft_SetRow's owner) + slot base 328 + 16).
- V: index -1: text 556 when the unit kind byte (+7264) is 1, else button 0's help text.
- V: a non-zero text goes into the text area at +6264 (text id +6360) and is refreshed (sub_14028F754).
- V: then calls slot 6 of the object at +16 with (screen, 108, value, 0), value = 1100 for index -1, 1200 / 1400 / 1500 for 0 / 1 / 2, else -1.
- I: the object at +16 is the screen's agent, as other add-ons post their events through it (sub_140176484 does the same with event 4).

## Open questions

? what event 108 with the values 1100..1500 drives.
