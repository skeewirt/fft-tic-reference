# ObjectiveBanner_Reset

- **Address:** `0x1401408A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ObjectiveBanner_Reset(void *banner)`
- **Callers:** sub_14013F40C, sub_1401406F8
- **Callees:** sub_1400F5860

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resets the objective banner: style cleared, its states stopped.

## Behavior

- V: the style dword at +104 = 0; stops all states of the nodes at +72, +56 and +64; sub_1400F5860 on the node at +48 with 4; resets the 'Show' / 'Hide' and 'ShowText' states.

## Referenced by

- Appears in flows: [ObjectiveBannerAnnounce](../flows/ObjectiveBannerAnnounce.md)

## Notes

Name is ours.

## Open questions

None recorded.
