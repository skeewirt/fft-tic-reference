# WorldMapAgent_Close

- **Address:** `0x140157488`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int64_t WorldMapAgent_Close(void *agent)`
- **Callers:** ClassicMenu_RunScreenStack, sub_1400E43B4
- **Callees:** UIAgent_DetachAddon, sub_140158A68

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Closes the world map's screen agent.

## Behavior

- V: detaches the agent's addons and clears its screen pointers (+64 to +96) when the map closes.

## State touched

- Calls: [UIAgent_DetachAddon](UIAgent_DetachAddon.md)

## Open questions

None recorded.
