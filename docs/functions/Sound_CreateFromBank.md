# Sound_CreateFromBank

- **Address:** `0x14050A470`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int Sound_CreateFromBank(void *memory, int sound_index, handle *sound, handle *bank, ...)`
- **Callers:** sub_14050A1A0, sub_14050AF50
- **Callees:** sub_1404FEFE0, sub_1404FDC90, sub_1404FE390, sub_1404FDC50, sub_140503930, sub_14053EB50, sub_14053F550, sub_14053FA70, sub_140540650, sub_14053F430, sub_1405365B0, sub_140506490

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the driver's Sound object for one sound of a loaded bank and starts it.

## Behavior

- V: in a .sab bank the Sound header's kind (+4) chooses the class: 1 Sound, 2 RandomSound, 3 OrderSound, 4 CycleSound, 5 SwitchSound. Kind 0, a kind above 5 or an empty slot ends with -1 and no sound.
- V: a bank that is not a .sab always gives VariationSound, which keeps the requested index.
- V: an index with bit 0x40000000 set is an id: the sounds of the bank are searched for that id (Sound +8). Without the bit it is the slot.
- V: then it calls the object's start function (virtual function 32), which chooses the takes; see behavior SoundTakeSelection.
- V: last, when the driver holds a table of volumes by sound name, the volume found for this sound's name is set on it.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md), [SoundTakeSelection](../behaviors/SoundTakeSelection.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Open questions

None recorded.
