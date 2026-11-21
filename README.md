# Tom and Jerry Tales decompilation (EU)

> **This game moved to [liolu/All-nds-decomp-games](https://github.com/liolu/All-nds-decomp-games/tree/main/games/T/tom-and-jerry-tales)** (`games/T/tom-and-jerry-tales`), with its whole history: every Nintendo DS decompilation in one repository, one game downloadable on its own (`python nds.py get tom-and-jerry-tales`). This repository is archived; issues and pull requests go there.

<!-- bytematch:start -->
[![Code](https://bytematch.dev/liolu/tom-and-jerry-tales-decomp.svg?label=Code&measure=matched_code_percent)](https://bytematch.dev/liolu/tom-and-jerry-tales-decomp) [![Data](https://bytematch.dev/liolu/tom-and-jerry-tales-decomp.svg?label=Data&measure=matched_data_percent)](https://bytematch.dev/liolu/tom-and-jerry-tales-decomp) [![Functions](https://bytematch.dev/liolu/tom-and-jerry-tales-decomp.svg?label=Functions&measure=matched_functions)](https://bytematch.dev/liolu/tom-and-jerry-tales-decomp)
<!-- bytematch:end -->

Nintendo DS, game code `AJTP`. Matching decompilation with Metrowerks mwccarm (compiler version still to be identified: `python tools/probe_compiler.py`).

No game assets in this repository: see `extract/README.md`.

## Progress

<!-- progress:start -->
`███████████████████░` **97.47%** of the code matched · data 100.00% · 1924/1932 functions

| Part of the code | Files | Functions | Share of all code |
|---|---|---|---|
| Auto-matched (raw m2c output, to clean up) | 1293 | 1303/1303 | 82.15% |
| NitroSDK (Nintendo's system library) | 215 | 340/340 | 6.60% |
| Reused from other decompilations, not merged into files yet | 88 | 88/88 | 4.11% |
| NitroSystem (Nintendo's middleware) | 84 | 134/134 | 2.48% |
| MSL (C standard library) | 38 | 49/49 | 1.64% |
| Other libraries | 10 | 10/10 | 0.49% |
| Game code: `src/data/` | 1373 | 0/0 | 0.00% |

*Updated 2026-11-11 by `python tools/match.py progress` ([DS Decomp Studio](https://github.com/liolu/ds-decomp-studio)). A function counts only when it compiles to the exact same bytes and the ROM still rebuilds byte for byte.*
<!-- progress:end -->

```shell
python tools/configure.py eu
ninja
python tools/match.py status
```

Created from the rayman-rr template. See `AGENTS.md` for the rules.
