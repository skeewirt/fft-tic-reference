# FFT: The Ivalice Chronicles — Reference

Reverse-engineering reference for the Steam remaster of **FINAL FANTASY TACTICS: The Ivalice Chronicles** (`FFT_enhanced.exe`): functions, runtime structures, globals, registries, shaders, render targets, file formats, flows and observed behaviours, every fact tagged by how it was established.

6401 records in 12 kinds; 3637 functions.

## By kind

| Kind | Records | What it covers |
|---|---|---|
| [Functions](docs/functions/README.md) | 3637 | Code: one page per function of the game executable: what it does, whom it calls, and the state it reads and writes. |
| [Event opcodes](docs/opcodes/README.md) | 242 | The event script language: one flat data record per opcode (format: docs/guides/opcodes-format.md). Index page only; the records are the documentation. |
| [Structures](docs/structs/README.md) | 635 | Runtime records: objects and blocks the game keeps in memory, field by field, with who writes and who reads each field. |
| [Globals](docs/globals/README.md) | 421 | Global variables and singletons at fixed addresses of the current build (build-aware RVAs in symbols/globals.json). |
| [Registries](docs/registries/README.md) | 78 | Name-to-id tables the engine builds at runtime (sampler, texture and constant-buffer slots, ...): every entry with its id, its value and its meaning. |
| [Shaders](docs/shaders/README.md) | 9 | GPU shader programs from the game's technique files: stage, interface, bindings and what they compute (in words; no bytecode). |
| [Shader programs](docs/programs/README.md) | 4 | Engine shader programs: a selector and program index resolved to its vertex and pixel shader, and the passes that use it. |
| [Render targets](docs/render-targets/README.md) | 8 | GPU surfaces the renderer keeps by index: size, format and what each one holds at which point of the frame. |
| [File formats](docs/formats/README.md) | 43 | Layouts of the game's file formats (described, never copied): headers, records, string pools. |
| [Flows](docs/flows/README.md) | 59 | Ordered sequences across functions and state: what happens in which order (a frame, a render pass, a load), and why the order matters. |
| [Observed behaviours](docs/behaviors/README.md) | 586 | Behaviour of the engine, driver or GPU that no single function owns (conversion rules, ordering effects, inherited state), with the evidence. |
| [Tables](docs/tables/README.md) | 679 | Where the game keeps its data tables, NXD files and the fixed tables inside the executable: what each holds, how it is keyed, how big its rows are, and which code reads it. Describes the tables; it does not reproduce their contents. |

## By area

| Area | Contents |
|---|---|
| [Ability data](docs/areas/ability-data.md) | Functions: 6, Structures: 12, Registries: 2, Flows: 1, Observed behaviours: 9, Tables: 14 |
| [Application and startup](docs/areas/app-startup.md) | Functions: 76, Structures: 6, Globals: 2, Registries: 1, Flows: 9, Observed behaviours: 7, Tables: 3 |
| [Battle](docs/areas/battle.md) | Functions: 822, Structures: 86, Globals: 70, Registries: 12, File formats: 10, Flows: 12, Observed behaviours: 204, Tables: 94 |
| [Data access](docs/areas/data.md) | Functions: 62, Structures: 112, Globals: 2, Registries: 4, File formats: 7, Flows: 3, Observed behaviours: 24, Tables: 116 |
| [Display](docs/areas/display.md) | Functions: 3, Structures: 5, Tables: 5 |
| [Errands](docs/areas/errands.md) | Functions: 42, Structures: 11, Globals: 3, Flows: 1, Observed behaviours: 6, Tables: 11 |
| [Event commands](docs/areas/event-commands.md) | Functions: 59 |
| [Event system](docs/areas/event-system.md) | Functions: 387, Structures: 41, Globals: 15, Registries: 6, File formats: 4, Flows: 8, Observed behaviours: 53, Tables: 29 |
| [Battle formulas](docs/areas/formulas.md) | Functions: 162, Globals: 2, Observed behaviours: 7 |
| [Graphics](docs/areas/graphics.md) | Functions: 253, Structures: 69, Globals: 14, Registries: 5, Shaders: 9, Shader programs: 4, Render targets: 8, File formats: 7, Flows: 7, Observed behaviours: 86, Tables: 47 |
| [Input](docs/areas/input.md) | Functions: 33, Structures: 12, Globals: 1, Registries: 4, Flows: 1, Observed behaviours: 3, Tables: 9 |
| [Items and shops](docs/areas/items.md) | Functions: 120, Structures: 28, Globals: 29, Registries: 2, Flows: 2, Observed behaviours: 23, Tables: 33 |
| [Job data](docs/areas/job-data.md) | Functions: 53, Structures: 17, Globals: 2, Registries: 1, Flows: 1, Observed behaviours: 37, Tables: 15 |
| [Job list and unlock](docs/areas/job-list.md) | Functions: 22, Structures: 3, Observed behaviours: 1, Tables: 1 |
| [Job tree](docs/areas/job-tree.md) | Functions: 44, Structures: 4, Flows: 1, Observed behaviours: 10 |
| [Math](docs/areas/math.md) | Functions: 8, Structures: 5, Tables: 7 |
| [Resource](docs/areas/resource.md) | Functions: 46, Structures: 7, Observed behaviours: 1, Tables: 15 |
| [Save data](docs/areas/save-data.md) | Functions: 152, Structures: 14, Globals: 8, Registries: 2, File formats: 4, Flows: 4, Observed behaviours: 10, Tables: 10 |
| [UI framework](docs/areas/ui-framework.md) | Functions: 1148, Structures: 180, Globals: 10, Registries: 35, File formats: 11, Flows: 9, Observed behaviours: 81, Tables: 233 |
| [Unit data](docs/areas/unit-data.md) | Functions: 100, Structures: 5, Globals: 9, Registries: 4, Observed behaviours: 23, Tables: 1 |
| [Unit rendering](docs/areas/unit-rendering.md) | Functions: 39, Structures: 18, Observed behaviours: 1, Tables: 20 |

## How this repository is organised

- `kinds/` defines every object type (fields, references, index columns). Adding a type is adding one file there and one template; see [kinds/README.md](kinds/README.md).
- `templates/` holds the page template of each kind; `areas.json` maps records to area pages.
- `data/<kind>.jsonl` holds one record per object (the source of every page, for tools and AI readers); `docs/<kind>/` holds the pages, `docs/areas/` the area pages, `docs/guides/` the conventions and process.
- `symbols/` maps names to build-specific addresses (RVAs, sizes and hash fingerprints only).
- Every page and record is generated from the research notes; references between objects are links, and the reverse lists (called by, read by, written by, used in, ...) are computed, never typed by hand.

## Conventions

See [docs/guides/conventions.md](docs/guides/conventions.md). In short: **V** decoded from code or data or confirmed live, **M** measured, **I** inferred, **?** unknown; addresses are build-specific; names are project names, not official ones; analysis notes only, no machine code, decompiled text or original bytes.

## No game files / no affiliation

No game assets, binaries, machine-code excerpts or original executable bytes are included. You need your own legally purchased copy of the game to use these notes.

FINAL FANTASY TACTICS is a trademark of Square Enix. This project is not affiliated with or endorsed by Square Enix.

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE). Share and adapt these notes for any purpose, including commercially, as long as you give attribution to the author (skeewirt), link the licence and say if you changed anything.

This repository holds original interpretation and notes only. It does not republish other people's content, and it contains no game code, game data or assets; the licence covers only the notes. Square Enix's game and its contents remain theirs.
