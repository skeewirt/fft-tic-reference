# StoryJobNamesByLanguage

- **Kind:** observed behaviour
- **Scope:** nxd.Job, every language
- **Area:** [Data access](../areas/data.md)
- **Affects:** [ClassicTextList](../formats/ClassicTextList.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Enhanced job table leaves the names of 18 story job rows empty in English (0, 6, 10, 11, 14, 19, 24, 28, 29, 33, 35, 49, 53..59) and in German, Korean and both Chinese tables; the Japanese table holds placeholders there ('J6', 'J10' ...); the French table names every one of them.

## Behavior

- V: French names: 6 Archichevalier, 10 and 11 Duc, 14 Pape, 19 Évêque, 24 Cardinal, 28 Sœur de Delita, 29 Archiduc, 33 Archisorcière, 35 Vicomte, 49 Faux saint, 53 Apothicaire, 54 Mage blanc, 55 Mage noir, 56 Maître yin-yang, 57 Écuyer, 58 Célia, 59 Lady.
- V: nxd.CharaName row n names the same person as job row n for these rows: 6 Delita, 10 Larg, 11 Goltanna, 14 Marcel, 19 Simon, 24 Delacroix, 28 Tietra, 29 Barrington, 33 Valmafra, 35 Ludovich, 49 Ajora (53..59 have no name row).
- V: the English speaker labels (nxd.Speaker) give some of these titles with the name: Duke Larg, Duke Goltanna, High Confessor Marcel, Cardinal Delacroix, Grand Duke Barrington, Elder Simon; the Classic job list (ClassicTextList) names all but 0 and 57..59.

## Open questions

None recorded.
