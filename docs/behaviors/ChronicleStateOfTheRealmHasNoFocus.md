# ChronicleStateOfTheRealmHasNoFocus

- **Kind:** observed behaviour
- **Scope:** Main menu > Chronicle > State of the Realm
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Chronicle's State of the Realm screen (ffto_bravestory_situation_map) is shown with no focused widget and no cursor: the story so far (Present / Past) and the whereabouts of the people, footer Back / Zoom. Back returns to the Chronicle cards with the cursor on the card it left.

## Behavior

- M: with the screen up, the GUI focus was empty and the layout was the only Chronicle screen shown besides the cards.
- M: the Encyclopedia (ffto_bravestory_glossary) and Events (ffto_bravestory_journal_ver02) screens take the focus themselves; the Encyclopedia's next-tab button moves Persons -> Locales and puts its cursor on the first row.
- M: the Chronicle cards sit at x 150 / 699 / 1249 on one row (Encyclopedia, State of the Realm, Events).

## Open questions

None recorded.
