# MoviesAreKeptInTwoSizesUnderOnePath

- **Kind:** observed behaviour
- **Scope:** engine (movies)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [Movie_Start](../functions/Movie_Start.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A movie row names one path; the file is read from movie/half or movie/full, which hold the same movies in two sizes.

## Behavior

- V (data): the 16 Enhanced movies are in movie/half/enhanced/ and movie/full/enhanced/ under the same names; the rows of nxd.MovieData say movie/enhanced/<name>.usm.
- V (seen live 2026-12-22): a file at a path the game does not have, named in the row's path fields, was played.
- V (data): two movies (09 and 21) have a Japanese file in path and an English one in localized_path; the others have one file for every language.

## Open questions

? what decides between the half and the full size (guess: the display resolution).
