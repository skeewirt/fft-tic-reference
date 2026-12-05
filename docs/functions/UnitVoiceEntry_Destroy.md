# UnitVoiceEntry_Destroy

- **Address:** `0x1401D8170`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void UnitVoiceEntry_Destroy(void *entry)`
- **Callers:** a scalar deleting destructor of the entry (vtable)
- **Callees:** sub_140099DCC, sub_140099E80, sub_1404F7D10

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Destructor of a unit voice entry: stops and releases its playing handles and releases the voice bank resource.

## Behavior

- V: walks the handle list (+40), releasing each handle, then releases the bank (+8).

## Notes

Read only as far as needed to name it.

## Open questions

None recorded.
