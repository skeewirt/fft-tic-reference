# Language_AddListener

- **Address:** `0x1400288E8`
- **Area:** [Application and startup](../areas/app-startup.md)
- **Prototype:** `void Language_AddListener(LanguageManager *mgr, const LanguageListener *listener)`
- **Callers:** GUICore_Ctor, sub_140090BC4 (the resource manager's start)
- **Callees:** std list helpers

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds a function to call when the text language changes.

## Behavior

- V: takes a 48-byte list node from the allocator at mgr +48 and copies the caller's 32 bytes to node +16: the function, its first argument, 16 more bytes.
- V: the node goes to the end of the list at +56; the count at +64 goes up.

## Referenced by

- Called by: [GUICore_Ctor](GUICore_Ctor.md)

## Open questions

? the listener's last 16 bytes.
