# Toy Story 2 decomp

A decompilation of **Toy Story 2: Buzz Lightyear to the Rescue!** (USA, `SLUS-00893`), set up with
[splat](https://github.com/ethteck/splat). It currently holds the split configuration for every code image on the
disc, a symbol map from our own reverse engineering, and the RE notes. No C is matched yet.

The PC port [psx-toy-story-2](https://github.com/SomeoneIsWorking/psx-toy-story-2) consumes this repository as a
submodule and reads its guest addresses from the symbol map.

## Bring your own disc

No game bytes are ever committed here: not the executable, not the modules, not the split assembly or data. Copy
the files from your own disc into `disc/` (gitignored), keeping the disc's layout:

```
disc/SLUS_008.93
disc/BITS/MEMORY.BIN
disc/FMV/FMV.BIN
disc/LEVEL01/LEVEL.BIN  LEVEL1.BIN   .. disc/LEVEL10/LEVEL.BIN  LEVEL1.BIN
```

Each config carries the file's SHA-1 and splat refuses a mismatch. The images are listed in `docs/overlays.md`.

## Progress

Counted by re-harness's `tools/decomp_progress.py` over the split: C is functions written in matched C, by count and by code bytes; named is functions the symbol map names; noted is functions a doc under `docs/` describes.

<!-- progress -->
| image | functions | C | C (bytes) | named | noted |
|---|---:|---:|---:|---:|---:|
| fmv | 63 | 0.0 % | 0.0 % | 3.2 % | 6.3 % |
| level01 | 7 | 0.0 % | 0.0 % | 0.0 % | 14.3 % |
| level01_1 | 22 | 0.0 % | 0.0 % | 0.0 % | 4.5 % |
| level02 | 12 | 0.0 % | 0.0 % | 0.0 % | 8.3 % |
| level02_1 | 5 | 0.0 % | 0.0 % | 0.0 % | 20.0 % |
| level03 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level03_1 | 9 | 0.0 % | 0.0 % | 0.0 % | 11.1 % |
| level04 | 7 | 0.0 % | 0.0 % | 0.0 % | 0.0 % |
| level04_1 | 15 | 0.0 % | 0.0 % | 0.0 % | 6.7 % |
| level05 | 9 | 0.0 % | 0.0 % | 0.0 % | 11.1 % |
| level05_1 | 5 | 0.0 % | 0.0 % | 0.0 % | 20.0 % |
| level06 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level06_1 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level07 | 6 | 0.0 % | 0.0 % | 0.0 % | 16.7 % |
| level07_1 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level08 | 5 | 0.0 % | 0.0 % | 0.0 % | 0.0 % |
| level08_1 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level09 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level09_1 | 2 | 0.0 % | 0.0 % | 0.0 % | 50.0 % |
| level10 | 8 | 0.0 % | 0.0 % | 0.0 % | 12.5 % |
| level10_1 | 3 | 0.0 % | 0.0 % | 0.0 % | 33.3 % |
| memory | 74 | 0.0 % | 0.0 % | 20.3 % | 31.1 % |
| slus_008.93 | 762 | 0.0 % | 0.0 % | 10.8 % | 20.1 % |
| **all** | **1026** | **0.0 %** | **0.0 %** | **9.6 %** | **19.3 %** |

As of 2026-12-16.
<!-- /progress -->

## Split

```
uv run --frozen splat split config/slus_008.93.yaml
uv run --frozen splat split config/overlays/level01.yaml     # one config per module
```

Output goes to `asm/<image>/` and `build/`, both gitignored. splat is pinned in `pyproject.toml`/`uv.lock`.

## Layout

| path | what |
|---|---|
| `config/slus_008.93.yaml`, `config/overlays/*.yaml` | splat configs, one per image |
| `config/symbols/<image>.txt` | the symbol map, splat `symbol_addrs` format; module configs also read `slus_008.93.txt` |
| `docs/overlays.md` | the image set, load slots and segment boundaries |
| `docs/re-frontier.md` | the ordered RE evidence chain |
| `docs/notes/` | behaviour notes on guest routines |
| `docs/prior-art.md` | other Toy Story 2 work, licences and what we take |

Notes cite psx-toy-story-2 paths (`game/...`, `docs/issues/...`) where a port owner or an issue holds the evidence.

## Licence

MIT (`LICENSE`), covering this repository's own files only. Toy Story 2 is © Disney/Pixar, developed by
Traveller's Tales and published by Activision; nothing of it is distributed here.

Built with AI assistance (Claude and other LLMs).
